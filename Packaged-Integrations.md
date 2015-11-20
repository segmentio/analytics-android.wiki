We're in the process of decoupling integrations from our main library. This lets partners host integrations themselves and eliminates the barrier of releasing independent updates to those integrations.

This update is an API compatible release, and the process for using our library hasn't changed significantly. The only change is how bundled integrations are picked up our library. Bundling an integration is a 2 step process:

1. Add the integration dependency.

2. Register it in your builder. 


# Installation

First, you need to install our SDK. Use the snapshot releases for now.

```groovy
repositories {
  mavenCentral()
  maven { url 'https://oss.sonatype.org/content/repositories/snapshots/' }
}

dependencies {
  compile 'com.segment.analytics.android:analytics-core:4.0.0-SNAPSHOT'
}
```

This will install *only* the Segment integration. If you need to add more integrations, add them as a dependency manually.

```groovy
  compile('com.segment.analytics.android.integrations:google-analytics:8.3.0-SNAPSHOT') {
    transitive = true
  }
  compile('io.branch.segment.analytics.android.integrations:library:1.0.0-RELEASE') {
    transitive = true
  }
  ...
```

Once you've setup your dependencies, you need to initialize our SDK with your bundled integrations.
```java
Analytics analytics = new Analytics.Builder(context, writeKey)
  .use(GoogleAnalyticsIntegration.FACTORY)
  .use(BranchIntegration.FACTORY)
  ...
  .build();
```

# Add Permissions

```xml
<!-- Required for internet. -->
<uses-permission android:name="android.permission.INTERNET"/>
```

You might need to add more permissions required by bundled integrations. Refer to their documentation for more details.

# Quickstart

The rest of the steps are the [same as before](https://segment.com/docs/libraries/android/quickstart/#step-4-identify-users).

# Migrating from v3

v4 is an API compatible release, but there are a few additional steps to bundle integrations.

* Add the integration dependencies.
```groovy
  compile('com.segment.analytics.android.integrations:google-analytics:1.0.0-SNAPSHOT') {
    transitive = true
  }
  compile('io.branch.segment.analytics.android.integrations:library:1.0.0-RELEASE') {
    transitive = true
  }
  ...
```

* Register them in your builder when you initialize the SDK.

```java
Analytics analytics = new Analytics.Builder(context, writeKey)
  .use(GoogleAnalyticsIntegration.FACTORY)
  .use(BranchIntegration.FACTORY)
  ...
  .build();
``` 

