# Dashboards
Highly summarized and numerical statuses.

* https://flutter-dashboard.appspot.com/benchmarks.html
  * [TODO] auto-regression alerts
* [TODO] issue count dashboard
  * ["severe: performance" + "TODAY"](https://github.com/flutter/flutter/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22severe%3A+performance%22+label%3A%22%E2%9A%A0+TODAY%22+)
  * ["severe: performance" + "severe: regression"](https://github.com/flutter/flutter/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22severe%3A+performance%22+label%3A%22severe%3A+regression%22+)
  * "[severe: performance" + "severe: customer blocker"](https://github.com/flutter/flutter/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22severe%3A+performance%22+label%3A%22severe%3A+customer+blocker%22+)
  * ["severe: performance" + "severe: customer critical"](https://github.com/flutter/flutter/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3A%22severe%3A+performance%22+label%3A%22severe%3A+customer+critical%22+)
  * ["severe: performance"](https://github.com/flutter/flutter/labels/severe%3A%20performance)
* [TODO] infra perf
  * flakiness
  * test time

# Tasks
Ongoing and planned work sorted by priority.

There is more performance work than what our limited resources can handle. Hence we're currently focusing on:

1. Measure engine size [#31498](https://github.com/flutter/flutter/issues/31498)

1. OOM crash [#31303](https://github.com/flutter/flutter/issues/31303), [#28307](https://github.com/flutter/flutter/issues/28037)

1. Correct first frame waiting in flutter driver tests [#31442](https://github.com/flutter/flutter/issues/31442)

1. Add API to report missed frames [#26154](https://github.com/flutter/flutter/issues/26154)

1. Mention "release" and "profile" mode in "Get Started" [#31439](https://github.com/flutter/flutter/issues/31439)

1. Font loading jank on iOS during app launch and switch [#28113](https://github.com/flutter/flutter/issues/28113); may depend on [#19350](https://github.com/flutter/flutter/issues/19350)

1. Initial shader compilation jank on flutter_gallery [#813](https://github.com/flutter/flutter/issues/813); depend on [#31442](https://github.com/flutter/flutter/issues/31442)

1. Slow bezier paths [#27453](https://github.com/flutter/flutter/issues/27453); see also [this comment](https://github.com/flutter/flutter/issues/17889#issuecomment-481522189)

1. Raster cache option for rotation [#24627](https://github.com/flutter/flutter/issues/24627); part of [#27952](https://github.com/flutter/flutter/issues/27952)

1. Show GPU thread times in Flutter Inspector IDE plugin [#31444](https://github.com/flutter/flutter/issues/31444)

1. Allow finer control of raster cache in RepaintBoundary [#27952](https://github.com/flutter/flutter/issues/27952)

1. Add API for asynchronously loading a font [#19350](https://github.com/flutter/flutter/issues/19350)

1. Support querying display refresh rate in engine for iOS and setup 120fps benchmarks on iPad Pro [#31450](https://github.com/flutter/flutter/issues/31450)

# Documents
Design, reference, tutorial articles, and technical publications.

* [Performance best practices](https://flutter.dev/docs/testing/best-practices)
* [How to profile and debug a performance issue](https://flutter.dev/docs/testing/ui-performance)
* [TODO] How to report a performance issue