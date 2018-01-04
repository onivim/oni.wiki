# Performance Profiling

Performance & responsiveness is very important for a text editor. It's important for Oni to minimize the latency of common operations - we should treat the app like we would a game, where frames-per-second and time-per-frame are important metrics.

In addition, we should maintain a quick & snappy start-up time. 

When working to improve performance, _measuring_ both _before_ and _after_ the fix is important. This not only validates the fix, but helps us focus on the proper areas. When optimizing a specific code path, we should first identify the __bottleneck__ - the most expensive piece - eliminate it, measure, and repeat if necessary.

Luckily, modern browsers give us lots of great tooling for optimizing performance! You can measure paint, layout, javascript execution time, memory usage, etc.

## Performance Tab

If you open the developer tools (`Control+Shift+P` -> `Open DevTools`), and open the `Performance` tab, you can benchmark performance.

> __TIP:__ Pressing `F5` or triggering a page reload here will let you benchmark start-up time!

As you can see from the screenshot below, you get a rich collection of data:

![image](https://user-images.githubusercontent.com/13532591/34545236-660b9128-f0a0-11e7-8f40-167c02fb80c0.png)

If you use our `Performance.startMeasure` and `Performance.endMeasure` API, these events will show up in the performance profiling window:

![image](https://user-images.githubusercontent.com/13532591/34545261-ab1a6ca8-f0a0-11e7-9b61-8cd1eb073617.png)

Highly recommend adding these liberally as part of features - they can be very helpful when we're looking at bottlenecks!

> __TIP:__ When profiling, try and reduce as much 'noise' as possible in the profile. This could mean limiting the profile to a single key stroke, or disabling some features to focus on a particular bottleneck.

## Paint and Rendering Performance

In addition to the `Performance` tab, there is also a paint profiler. This will show the regions the browser needs to re-paint when the DOM or canvas has changed. It's important to minimize paints, because they are very expensive.

You can get to the paint profiler by using the `Rendering` tool:
![image](https://user-images.githubusercontent.com/13532591/34545371-777e831a-f0a1-11e7-9b43-70f18a1f1c7a.png)

And make sure `Paint Flashing` is enabled:
![image](https://user-images.githubusercontent.com/13532591/34545405-a0d5b7d8-f0a1-11e7-9930-dde0d43f8ec8.png)

Here's an example of what it looks like on my current build:
![paint-flashes](https://user-images.githubusercontent.com/13532591/34545445-e886588a-f0a1-11e7-8248-96de9bc9179f.gif)

> NOTE: Due to the FPS of my gif recorder, not all the flashes were recorded.

You can see that every time I type, the _entire row_ needs to be repainted, by the green flash. This isn't ideal, and is what #1129 is tracking. We've had even worse issues in the past - for example, in some cases, the entire screen would need to be repainted! These type of over-painting bugs can have a huge impact on performance and responsiveness.