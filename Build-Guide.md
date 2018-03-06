_Once you have built PSTL artifacts, you may be interested in the [PSTL Install Guide][PSTL-install-guide]._

---

## Prerequisites

To build PSTL, you will need to make sure the following components are available in your build environment:

* Java 8
* Maven 3
* RPM Build tools

If you use `brew`, this is generally as simple as:

~~~
brew update
brew tap caskroom/versions
brew cask install java8
brew install maven
brew install rpm
~~~

Once these dependencies are installed on your system, you will also need to configure your maven settings with Apple's Artifactory repositories. If you are not familiar with Maven, please read the [Maven Settings Reference][mvn-settings].

~~~xml
<servers>
  <server>
    <id>central</id>
    <username>${security.getCurrentUsername()}</username>
    <password>${security.getEscapedEncryptedPassword()}</password>
  </server>
  <server>
    <id>snapshots</id>
    <username>${security.getCurrentUsername()}</username>
    <password>${security.getEscapedEncryptedPassword()}</password>
  </server>
</servers>
~~~

~~~xml
<profiles>
  <profile>
    <id>artifactory</id>
    <repositories>
      <repository>
        <snapshots>
          <enabled>false</enabled>
        </snapshots>
        <id>central</id>
        <name>libs-release</name>
        <url>https://artifacts.apple.com/libs-release</url>
      </repository>
      <repository>
        <snapshots />
        <id>snapshots</id>
        <name>libs-snapshot</name>
        <url>https://artifacts.apple.com/libs-snapshot</url>
      </repository>
    </repositories>
    <pluginRepositories>
      <pluginRepository>
        <snapshots>
          <enabled>false</enabled>
        </snapshots>
        <id>central</id>
        <name>plugins-release</name>
        <url>https://artifacts.apple.com/plugins-release</url>
      </pluginRepository>
      <pluginRepository>
        <snapshots />
        <id>snapshots</id>
        <name>plugins-release</name>
        <url>https://artifacts.apple.com/plugins-release</url>
      </pluginRepository>
    </pluginRepositories>
  </profile>
</profiles>
<activeProfiles>
  <activeProfile>artifactory</activeProfile>
</activeProfiles>
~~~

## RPM

To build PSTL's RPM(s), run the following:

~~~
mvn clean install -Passembly-rpm
~~~

The generated RPM(s) will be located under `pstl-assembly-rpm/target/rpm/pstl-assembly_2.11/RPMS/*/*`. To learn more about about how our RPM(s) are generated, please consult the following resources:

1. [RPM Maven Plugin][mvn-rpm-plugin]
2. [PSTL Assembly RPM POM][PSTL-assembly-rpm-pom]

## Tarball

To build PSTL's tarball, run the following:

~~~
mvn clean install -Passembly
~~~

The generated tarball will be located under `pstl-assembly/target`. To learn more about how our RPM(s) are generated, please consult the following resources:

1. [Maven Assembly Plugin][mvn-assembly-plugin]
2. [PSTL Assembly POM][PSTL-assembly-pom]

[PSTL-install-guide]: Install-Guide
[PSTL-assembly-pom]: https://github.pie.apple.com/GDCS-DCI/PSTL/blob/RDAR34400157/pstl-assembly/pom.xml
[PSTL-assembly-rpm-pom]: https://github.pie.apple.com/GDCS-DCI/PSTL/blob/RDAR34400157/pstl-assembly-rpm/pom.xml
[mvn-settings]: https://maven.apache.org/settings.html
[mvn-assembly-plugin]: http://maven.apache.org/plugins/maven-assembly-plugin/
[mvn-rpm-plugin]: http://www.mojohaus.org/rpm-maven-plugin/