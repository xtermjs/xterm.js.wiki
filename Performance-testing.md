## Automated/repeatable

https://github.com/xtermjs/xterm-benchmark is used for measuring overall performance and can drill down into specific scenarios

## Manual testing

### Renderer

A renderer's frame count and average frame time (ms) can be measured by adding this to the particular renderer file:

```ts
(<any>window).frames = [];
(<any>window).report = () => {
  const frames = (<any>window).frames as number[];
  const average = Math.round(frames.reduce((p, c) => p + c, 0) / frames.length * 100) / 100;
  console.log(`frames ${frames.length}, average ${average}ms`);
};
```

Then adding this to the top of the _renderRows function:

```ts
const startTime = performance.now();
```

And this _above_ the event emit call:

```ts
(<any>window).frames.push(performance.now() - startTime);
```