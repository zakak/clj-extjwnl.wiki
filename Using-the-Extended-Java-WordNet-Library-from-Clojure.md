[clj-extjwnl](https://github.com/zakak/clj-extjwnl) provides a Clojure wrapper around
the [Extended Java WordNet Library (extJWNL)](https://github.com/extjwnl/extjwnl). It may
be limiting for advanced usage, so here we'll explore using Clojure's Java
[interop](https://clojure.org/reference/java_interop) which gives us full
access to the underlying library.

extJWNL's [Getting started section](https://github.com/extjwnl/extjwnl)
shows dependencies in a
[pom.xml](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html#What_is_a_POM)
used by [Maven](https://maven.apache.org/what-is-maven.html):

```xml
<!-- main library dependency -->
<dependency>
    <groupId>net.sf.extjwnl</groupId>
    <artifactId>extjwnl</artifactId>
    <version>2.0.2</version>
</dependency>
<!-- Princeton WordNet 3.1 data dependency -->
<dependency>
    <groupId>net.sf.extjwnl</groupId>
    <artifactId>extjwnl-data-wn31</artifactId>
    <version>1.2</version>
</dependency>
```

Clojure projects can also use Maven for dependencies, we just need to
translate the XML into something our tooling understands.

The same dependencies using
a [`deps.edn`](https://clojure.org/guides/deps_and_cli) file looks
like this:

```clojure
{:deps
  ; main library dependency
 {net.sf.extjwnl/extjwnl           {:mvn/version "2.0.2"}
  ; Princeton WordNet 3.1 data dependency
  net.sf.extjwnl/extjwnl-data-wn31 {:mvn/version "1.2"}}}
```

In the same directory as our `deps.edn`,
start a [`clj` REPL](https://clojure.org/guides/deps_and_cli#_running_a_repl_and_using_libraries):

```bash
$ clj
Downloading: net/sf/extjwnl/extjwnl/2.0.2/extjwnl-2.0.2.pom from https://repo1.maven.org/maven2/
Downloading: net/sf/extjwnl/extjwnl-parent/2.0.2/extjwnl-parent-2.0.2.pom from https://repo1.maven.org/maven2/
Downloading: net/sf/extjwnl/extjwnl-data-wn31/1.2/extjwnl-data-wn31-1.2.pom from https://repo1.maven.org/maven2/
Downloading: net/sf/extjwnl/extjwnl-parent/1.8.0/extjwnl-parent-1.8.0.pom from https://repo1.maven.org/maven2/
Downloading: net/sf/extjwnl/extjwnl/2.0.2/extjwnl-2.0.2.jar from https://repo1.maven.org/maven2/
Downloading: net/sf/extjwnl/extjwnl-data-wn31/1.2/extjwnl-data-wn31-1.2.jar from https://repo1.maven.org/maven2/
Clojure 1.10.0
user=>
```

extJWNL's
[examples](https://github.com/extjwnl/extjwnl/blob/master/utilities/src/main/java/net/sf/extjwnl/utilities/Examples.java)
make Dictionary seem like a good place to start. In the REPL:

```clojure
; Java: import net.sf.extjwnl.dictionary.Dictionary;
user=> (import 'net.sf.extjwnl.dictionary.Dictionary)
net.sf.extjwnl.dictionary.Dictionary

; Java: Dictionary dict = Dictionary.getDefaultResourceInstance();
user=> (def dict (Dictionary/getDefaultResourceInstance))
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
#'user/dict
```

extJWNL uses [SLF4J](http://www.slf4j.org/) for logging and we didn't
include it in our dependencies. To disable that message we could add
slf4j-nop to our `deps.edn`:

```clojure
{:deps
  ; main library dependency
 {net.sf.extjwnl/extjwnl           {:mvn/version "2.0.2"}
  ; Princeton WordNet 3.1 data dependency
  net.sf.extjwnl/extjwnl-data-wn31 {:mvn/version "1.2"}
  ; no-operation logger
  org.slf4j/slf4j-nop              {:mvn/version "1.7.25"}}
```

Let's try again:

```clojure
$ clj
Clojure 1.10.0
; Java: import net.sf.extjwnl.dictionary.Dictionary;
user=> (import 'net.sf.extjwnl.dictionary.Dictionary)
net.sf.extjwnl.dictionary.Dictionary

; Java: Dictionary dict = Dictionary.getDefaultResourceInstance();
user=> (def dict (Dictionary/getDefaultResourceInstance))
#'user/dict
```

That's better.

Clojure's interop provides full access to the
[Java API](http://extjwnl.sourceforge.net/javadocs/index.html) so we can experiment.

```clojure
; Java: dict.lookupAllIndexWords("dog");
user=> (.lookupAllIndexWords dict "dog")
;;=> ... "[IndexWordSet: [IndexWord: [Lemma: dog] [POS: noun]][IndexWord: [Lemma: dog] [POS: verb]]]"
```

IndexWordSet? Check the [Java API docs](http://extjwnl.sourceforge.net/javadocs/index.html). Looks like
getIndexWordCollection gives us something that works with Clojure's
map, filter, etc.

```clojure
; Java: dict.lookupAllIndexWords("dog").getIndexWordCollection();
(.getIndexWordCollection
    (.lookupAllIndexWords dict "dog")) ;;=> ... "[[IndexWord: [Lemma: dog] [POS: noun]], [IndexWord: [Lemma: dog] [POS: verb]]]"

; Use map to call methods on the IndexWord objects.
(->> (.lookupAllIndexWords dict "dog")
     (.getIndexWordCollection)
     (map #(.getPOS %))) ;;=> (... "[POS: noun]"] ... "[POS: verb]"])
```

Now we're looking a bit more like Clojure and a bit less like Java.

From here, hopefully you'll be comfortable reading
[extJWNL's documentation](https://github.com/extjwnl/extjwnl/wiki/Documentation)
directly. Who needs [wrappers](https://github.com/zakak/clj-extjwnl)
anyway?
