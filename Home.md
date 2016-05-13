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


[mineclipse]: http://wiki.eclipse.org/FAQ_What_is_the_minimal_Eclipse_configuration%3F
[somin1]: http://stackoverflow.com/questions/12827104/executing-headless-eclipse-in-command-line
[soosgi]: http://stackoverflow.com/questions/4673406/programatically-start-osgi-equinox
[zapsetup]: https://github.com/jonpasski/zap-tutorial/wiki#setup
[embedosgi]: http://njbartlett.name/2011/07/03/embedding-osgi.html
[mvnshade]: https://maven.apache.org/plugins/maven-shade-plugin/