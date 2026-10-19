To get started, clone this repo and run `.\gradlew publishToMavenLocal`

Then add `mavenLocal()` to the dependencies of your consumer project.
Add the `implementation("net.natsirt.colorfqrcodes:colorfqrcodes1.0.0")` to your `build.gradle.kts` file.

Heres an example:
```
repositories {
	mavenLocal()
	mavenCentral()
}

dependencies {
	implementation("net.natsirt.colorfqrcodes:colorfqrcodes:1.0.0")
}
```