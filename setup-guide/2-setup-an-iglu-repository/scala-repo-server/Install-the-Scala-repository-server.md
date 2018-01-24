[**HOME**](Home) > [**IGLU SETUP GUIDE**](Setting-up-Iglu) > [**SETTING UP A REPOSITORY**](Setting-up-a-repository) > Install the Scala repository server

## 1. Dependencies

You will need version 7 (aka 1.7) of the Java Runtime Environment installed.
Additionally, you will need [Scala](http://scala-lang.org/) and
[sbt](http://www.scala-sbt.org/) if you want to compile the code from source.

## 2. Installing the executable jarfile

You can choose to either:

1. Download the Scala repository server executable jarfile, _or:_
2. Compile it from source

## 2.1 Download the executable jarfile

To get a local copy you can download the jarfile directly from [bintray](http://dl.bintray.com/snowplow/snowplow-generic/)

## 2.2 Compile from source

Alternatively, you can build it from source.

To do so, clone the Iglu repository:

    git clone https://github.com/snowplow/iglu.git

Navigate to the Scala repository server folder:

    cd 2-repositories/scala-repo-server/

Use `sbt assembly` to resolve dependencies, compile the source and build the
jarfile.

The jarfile will be saved as `iglu-server-0.1.0` in the `target/scala-2.10`
subdirectory.

Next: [[Configure the Scala repository server]]
