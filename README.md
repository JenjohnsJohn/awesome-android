# awesome-android

Curated Android packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [androidx.room:room-runtime](https://developer.android.com/jetpack/androidx/releases/room) | Persist structured records | `implementation("androidx.room:room-runtime:<version>")` |
| [androidx.work:work-runtime-ktx](https://developer.android.com/jetpack/androidx/releases/work) | Schedule deferred synchronization | `implementation("androidx.work:work-runtime-ktx:<version>")` |
| [com.squareup.retrofit2:retrofit](https://central.sonatype.com/artifact/com.squareup.retrofit2/retrofit) | Map HTTP endpoints to interfaces | `implementation("com.squareup.retrofit2:retrofit:<version>")` |
| [com.squareup.okhttp3:okhttp](https://central.sonatype.com/artifact/com.squareup.okhttp3/okhttp) | Control transport timeouts | `implementation("com.squareup.okhttp3:okhttp:<version>")` |
| [org.jetbrains.kotlinx:kotlinx-coroutines-android](https://central.sonatype.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-android) | Scope asynchronous work | `implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:<version>")` |
| [androidx.datastore:datastore-preferences](https://developer.android.com/jetpack/androidx/releases/datastore) | Store small preferences | `implementation("androidx.datastore:datastore-preferences:<version>")` |

## Evaluation exercise

Queue an edit in airplane mode. Restart before restoring connectivity and verify the worker applies the edit once. Keep records in Room and preferences in DataStore.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
