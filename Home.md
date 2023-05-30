# Home

Here we mainly introduce the technologies used in the project.

## Contents

* Authentication
  * [JWT](JWT)
* Profiling
  * [Multithreading](Multithreading)
* Protocol
  * [RSocket](RSocket)
* Database
  * [SQL Query](SQL-Query)
  * [Database Transaction](Database-Transaction)
  * [MySQL Master Slave Replication](MySQL-Master-Slave-Replication)
  * [MySQL InnoDB Cluster](MySQL-InnoDB-Cluster)
* Cache
  * [Cache Algorithms](Cache-Algorithms)
  * [Bloom Filter](Bloom-Filter)
  * [Redis Cluster](Redis-Cluster)
* Message Queue
  * [RabbitMQ Cluster](RabbitMQ-Cluster)
* Deployment
  * [Docker](Docker)
  * [Kubernetes](Kubernetes)

## How to Switch Between Java Versions on Mac

On Mac you can install Java/JVM with brew’s [openjdk formulae](https://formulae.brew.sh/formula/openjdk).:

```bash
# version 17
brew install openjdk@17
sudo ln -sfn /usr/local/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
# version 11
brew install openjdk@11
sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk
# version 8
brew install openjdk@8
sudo ln -sfn /usr/local/opt/openjdk@8/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-8.jdk
```

### Javahome Function

```shell
javahome() {
  unset JAVA_HOME 
  export JAVA_HOME=$(/usr/libexec/java_home -v "$1");
  java -version
}
alias j1.8='javahome 1.8'
alias j11='javahome 11'
alias j17='javahome 17'
```

### Javahome Function in Action

```bash
$ j17
openjdk version "17.0.1" 2021-10-19
OpenJDK Runtime Environment Homebrew (build 17.0.1+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.1+0, mixed mode, sharing)
$ j11
openjdk version "11.0.12" 2021-07-20
OpenJDK Runtime Environment Homebrew (build 11.0.12+0)
OpenJDK 64-Bit Server VM Homebrew (build 11.0.12+0, mixed mode)
$ j1.8
openjdk version "1.8.0_312"
OpenJDK Runtime Environment (build 1.8.0_312-bre_2021_10_20_23_15-b00)
OpenJDK 64-Bit Server VM (build 25.312-b00, mixed mode)
```