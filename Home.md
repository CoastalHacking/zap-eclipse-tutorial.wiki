Goals:

* Create a [minimal Eclipse product][mineclipse] ([SO post][somin1])
* Embed this product into a ZAP extension.
* [Launch][soosgi] the product and verify it's working.

## Setup

Building off the setup described [here][zapsetup], install the following (via the Mars.2 site):

* Eclipse Platform SDK
* Eclipse Plugin Development Tools
* Equinox Target Components

## Baby Step 1: Equinox in ZAP

From the perspective of the ZAP extension, ZAP needs the OSGi API to programmatically start up some OSGi framework. And some OSGi framework needs to be available on the class path. So let's start here:

* ZAP extension
* OSGi API
* Equinox runtime

It seems I wanna hook into `org.parosproxy.paros.extension.Extension.init` first. Following Neil Bartlett's [How To Embed OSGi][embedosgi], I've copypasta'd the following into `init`:

```java
FrameworkFactory frameworkFactory = ServiceLoader.load(FrameworkFactory.class).iterator().next();
Map<String, String> config = new HashMap<String, String>();
// TODO: add some config properties
Framework framework = frameworkFactory.newFramework(config);
framework.start();
```

And [shaded][mvnshade] the jar. Hmm, ZAP prints this out in the log:

```
2016-05-13 08:30:04,852 [ZAP-BootstrapGUI] ERROR AddOnLoaderUtils - Declared "extension" is not of type "org.parosproxy.paros.extension.Extension": us.passki.tutorial.zap.TutorialExtension
```

### Digression into Classloader Issues

WTF? `TutorialExtension` is already extending `o.p.p.e.ExtensionAdaptor`, which implements `o.p.p.e.Extension`. OK, gonna implement that interface directly...

Nope.

Alright, debug run in Eclipse w/ a breakpoint:

`org.zaproxy.zap.control.AddOnLoaderUtils.loadAndInstantiateClassImpl(AddOnClassLoader, String, Class<T>, String)`:
```java
if (!clazz.isAssignableFrom(cls)) {
    LOGGER.error("Declared \"" + type + "\" is not of type \"" + clazz.getName() + "\": " + classname);
    return null;
}
```

With these variables:

```
addOnClassLoader	AddOnClassLoader  (id=39)	
classname	"us.passki.tutorial.zap.TutorialExtension" (id=42)	
clazz	Class<T> (org.parosproxy.paros.extension.Extension) (id=47)	
type	"extension" (id=50)	
cls	Class<T> (us.passki.tutorial.zap.TutorialExtension) (id=54)	
```

I implemented the `Extension` interface directly, so I dunno what's up here. The class is loaded by ZAP OK enough...

OH, **derp**. I compile against a different class file than what's being executed. Derp-a derp...

Let's try this with the stock ZAP file, which I should have done in the first place :)

* rm'd the repo
* Installed the distributed ZAP jar
* cp'd to the `plugin/` dir
* Ran distributed ZAP binary via `zap.sh`

Welp, that didn't work either... hmm...

* Verified that `zap.sh` calls the same jar installed above: `+ exec java -Xmx512m -Xdock:icon=../Resources/ZAP.icns -jar /Users/jonpasski/bin/ZAP_2.4.3/zap-2.4.3.jar`
* Nuked the `~/.m2/repository/org/owasp/zap/zap-api` directory
* Nuked repo and re-installed: `mvn install:install-file -DlocalRepositoryPath=repo -DcreateChecksum=true -Dpackaging=jar -Dfile=/Users/jonpasski/bin/ZAP_2.4.3/zap-2.4.3.jar -DgroupId=org.owasp.zap -DartifactId=zap-api -Dversion=2.4.3`
* Re-packaged extension: `mvn clean package`
```
[INFO] Replacing original artifact with shaded artifact.
[INFO] Replacing /Users/jonpasski/git/jonpasski/zap-tutorial/target/tutorial-alpha-1.zap.jar with /Users/jonpasski/git/jonpasski/zap-tutorial/target/zap-tutorial-0.0.1-SNAPSHOT-shaded.jar
```
* And re-installed extension: `cp target/tutorial-alpha-1.zap.jar ~/bin/ZAP_2.4.3/plugin/tutorial-alpha-1.zap`

I still see `2016-05-13 10:26:23,441 [ZAP-BootstrapGUI] ERROR AddOnLoaderUtils - Declared "extension" is not of type "org.parosproxy.paros.extension.Extension": us.passki.tutorial.zap.TutorialExtension` in the logs...

The md5's of the jars are the same. OK, I'm missing something.

Hmm, I wonder if the shading is including the ZAP jar, which will come from a different class loader?

OK, the shaded jar contained the ZAP jar, which is redundant and probably screwing up things. I set the dependency scope to `provided` for the ZAP jar and verified the shaded version doesn't contain it anymore (which it did).

**THIS WORKS**  So yeah, don't derp and include jars that will be on ZAP's class path within the shaded jar :)

### Hurdle 2

After properly shading the jar, I see this:

```
17747 [ZAP-BootstrapGUI] ERROR org.parosproxy.paros.extension.ExtensionLoader  - 
java.util.NoSuchElementException
	at java.util.ServiceLoader$LazyIterator.next(ServiceLoader.java:357)
	at java.util.ServiceLoader$1.next(ServiceLoader.java:445)
	at us.passki.tutorial.zap.TutorialExtension.init(TutorialExtension.java:34)
	at org.parosproxy.paros.extension.ExtensionLoader.initAllExtension(ExtensionLoader.java:1037)
	at org.parosproxy.paros.extension.ExtensionLoader.startLifeCycle(ExtensionLoader.java:528)
	at org.parosproxy.paros.control.AbstractControl.loadExtension(AbstractControl.java:57)
	at org.parosproxy.paros.control.Control.init(Control.java:114)
	at org.parosproxy.paros.control.Control.initSingletonWithView(Control.java:286)
	at org.zaproxy.zap.GuiBootstrap.initControlAndPostViewInit(GuiBootstrap.java:200)
	at org.zaproxy.zap.GuiBootstrap.access$1(GuiBootstrap.java:199)
	at org.zaproxy.zap.GuiBootstrap$2.run(GuiBootstrap.java:144)
	at java.lang.Thread.run(Thread.java:745)
```

I'm guessing ZAP's class loader can't find the shaded class. This seems correct when stepping through via a debugger: `org.zaproxy.zap.control.AddOnClassLoader` is the class loader and yeah, it can't find it.

Hmm, that doesn't seem correct...

```java
private FrameworkFactory getFrameworkFactory() {
	FrameworkFactory frameworkFactory;
	// http://stackoverflow.com/a/1983870
	URL location = getClass().getProtectionDomain().getCodeSource().getLocation();
	// http://stackoverflow.com/a/60775
	URLClassLoader shadedLoader = new URLClassLoader(new URL[] { location }, getClass().getClassLoader());
	frameworkFactory = ServiceLoader.load(FrameworkFactory.class, shadedLoader).iterator().next();
	return frameworkFactory;
}
```

Still causes an exception. The `ServiceLoader` needs a hint in the `META-INF/services` directory. Looking at the shaded jar, there's no such directory. So let's see if it's in the original Equinox jar...

```
jar -tf ~/.m2/repository/org/eclipse/equinox/osgi/3.1.1/osgi-3.1.1.jar META-INF
META-INF/
META-INF/MANIFEST.MF
```

Not inspiring...

Oh, foo. It seems the Equinox dependencies in Central are stale and not up to date... I'm guessing I'll need to use Tycho at this point... But not for this proof of concept! :D

Adjusting the dependency to use Equinox 3.8 (org.eclipse:org.eclipse.osgi:3.8.0.v20120529-1548) offers an implementation that defines a service in META-INF, whoop! I had to update the methods a bit:

```java
@Override
public void init() {

  FrameworkFactory frameworkFactory = getFrameworkFactory();
  if (frameworkFactory != null) {
    Map<String, String> config = new HashMap<String, String>();
    // TODO: add some config properties
    Framework framework = frameworkFactory.newFramework(config);
    try {
      System.out.println("Starting OSGi...");
      framework.start();
    } catch (BundleException e) {
      // TODO Auto-generated catch block
      e.printStackTrace();
    }
  } else {
    // TODO log
  }
}

private FrameworkFactory getFrameworkFactory() {
  FrameworkFactory frameworkFactory = null;
  // http://stackoverflow.com/a/1983870
  URL location = getClass().getProtectionDomain().getCodeSource().getLocation();
  // http://stackoverflow.com/a/60775
  URLClassLoader shadedLoader = new URLClassLoader(new URL[] { location }, getClass().getClassLoader());
  try {
    Iterator<FrameworkFactory> iter = ServiceLoader.load(FrameworkFactory.class, shadedLoader).iterator();
    if (iter.hasNext())
      frameworkFactory = iter.next();
  } catch (Exception ex) {
    // ZAP throws an exception if no implementation is found
    // via org.parosproxy.paros.extension.ExtensionLoader
  }
  return frameworkFactory;
}
```

And updated the shade configuration in `pom.xml`:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>2.4.3</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
      <!--  http://stackoverflow.com/a/6743609  -->
      <configuration>
        <filters>
          <filter>
            <artifact>*:*</artifact>
            <excludes>
              <exclude>META-INF/*.SF</exclude>
              <exclude>META-INF/*.DSA</exclude>
              <exclude>META-INF/*.RSA</exclude>
            </excludes>
          </filter>
        </filters>
      </configuration>
    </execution>
  </executions>
</plugin>
```

Works!

```
5441 [ZAP-BootstrapGUI] INFO org.parosproxy.paros.extension.filter.FilterFactory  - loaded filter Send ZAP session request ID
Starting OSGi...
286354 [ZAP-BootstrapGUI] INFO org.parosproxy.paros.extension.ExtensionLoader  - Initializing Allows ZAP to check for updates
...
288918 [ZAP-BootstrapGUI] INFO org.parosproxy.paros.extension.ExtensionLoader  - Initializing us.passki.tutorial.zap.TutorialExtension
1857059 [AWT-EventQueue-0] INFO org.parosproxy.paros.control.Control  - New Session

```

So we got a ZAP extension loading an OSGi runtime. Not a big deal, but I stumbled a lot getting there :)

## Baby Step 2: Create Plug-in That Bundles Equinox

Equinox 3.8 was released 4 years ago :-/  The newest version is 3.10. However, that's not available in Maven it seems. It is available in Eclipse's p2 repository.

And this is where Jon gets sad. AFAIK, the only maven plugin that **consumes** p2 sites is Tycho. Additionally, regardless of Equinox or not, I'll eventually need other dependencies like Platform, EMF, EMFStore, which are presumably only in p2. So at least for those, I'll need to create a Tycho `eclipse-plugin` that bundles all those together into a jar. That jar can be shaded with the ZAP extension no problem (and be made available to Maven central if I care to, or packaged in a local repo).

How I see the current steps:

* Create a Tycho plugin that requires `org.eclipse.osgi`
* Create a Tycho plugin that contains the other p2 dependencies (i.e. EMF and friends)
* Shade the above two plugins into the extension (and removing the `org.eclipse.osgi` dependency)
* And test!

So in this step we'll create a Tycho plugin that **only** includes Equinox. The idea is maybe, just maybe, another OSGi runtime could be used instead of Equinox. (EMF should via bug [328227][bz328227]; EMFStore shouldn't care about its OSGi container.) So this plugin technically could be swapped of for whatever reason (maybe an R5 or R6 runtime...)

This tycho-users [forum post][tushaded] I think hits on what I want to do. The follow-up post mentions using Apache Felix's maven-bundle-plugin `<Embed-Dependency>` directive and points to a git repo for the plugin. The plugin [documentation][mbpembed] seems decent enough. Tycho has documentation on ["pom first"][tychofirst] that shows how to integrate both plugins: the Tycho one depending on the Felix one. This is kinda backwards from what I want (but totally makes sense from how I understand what Felix is trying to accomplish). They're bundling the Maven dependencies for the Tycho plugin.

This [SO post][somvndep] seems to scratch my itch directly. Another approach possibly [here][emfp2]. Going with the former since this seems the most straightforward and simplest, at least to me :)

(Note: Tycho at 0.25 and beyond requires Java 1.8 to compile; ZAP uses Java 1.7. So some settings need to be tweaked...)

Following the SO post's instruction on creating the fat bundle works. However, the shaded ZAP extension jar, which has a dependency on the fat OSGi bundle, only shows `META-INF/maven/us.coastalhacking/us.coastalhacking.semiotics.extensions.proxies.osgi/pom.properties` being included. This is because the repackaged jar doesn't overwrite the un-repackaged jar. So on the ZAP plugin I have to specify the classier `repackaged`, which is the `id` specified in the maven assembly doc. Schweet! This works:

```
jar tf extensions/zap/target/semiotics-alpha-1.zap.jar org/eclipse | wc -l
     537
```

That is one fat jar... Now let's see if this works :)

... and it does! (local testing via Eclipse debug).

### 

[mineclipse]: http://wiki.eclipse.org/FAQ_What_is_the_minimal_Eclipse_configuration%3F
[somin1]: http://stackoverflow.com/questions/12827104/executing-headless-eclipse-in-command-line
[soosgi]: http://stackoverflow.com/questions/4673406/programatically-start-osgi-equinox
[zapsetup]: https://github.com/jonpasski/zap-tutorial/wiki#setup
[embedosgi]: http://njbartlett.name/2011/07/03/embedding-osgi.html
[mvnshade]: https://maven.apache.org/plugins/maven-shade-plugin/
[p2readme]: https://github.com/reficio/p2-maven-plugin 
[bz328227]: https://bugs.eclipse.org/bugs/show_bug.cgi?id=328227
[tushaded]: https://dev.eclipse.org/mhonarc/lists/tycho-user/msg05976.html
[mbpembed]: http://felix.apache.org/documentation/subprojects/apache-felix-maven-bundle-plugin-bnd.html#embedding-dependencies
[tychofirst]: https://wiki.eclipse.org/Tycho/How_Tos/Dependency_on_pom-first_artifacts
[somvndep]: http://stackoverflow.com/a/6710870
[emfp2]: http://thomaskratz.blogspot.de/2013/04/consuming-emf-bundles-from-p2-with.html
