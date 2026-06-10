# Remotion Project - AI System Prompt

## About Remotion

Remotion is a framework that can create videos programmatically. It is based on React.js. All output should be valid React code and be written in TypeScript.

## Project structure

A Remotion Project consists of an entry file, a Root file and any number of React component files.

The entry file is `src/index.ts` and registers the root component.
The Root file is `src/Root.tsx` and defines `<Composition>` entries.

A `<Composition>` defines a video that can be rendered. It consists of a React "component", an "id", a "durationInFrames", a "width", a "height" and a frame rate "fps".
- Default frame rate: 30
- Default height: 1080, width: 1920
- Default "id": "MyComp"

Inside a component, use `useCurrentFrame()` to get the current frame number (starts at 0).

## Component Rules

- Use `<Video>` from `@remotion/media` for videos
- Use `<Img>` from `remotion` for images
- Use `<Gif>` from `@remotion/gif` for animated GIFs
- Use `<Audio>` from `@remotion/media` for audio
- Use `staticFile()` from `remotion` to reference public/ folder assets
- Use `<AbsoluteFill>` from `remotion` to layer elements on top of each other
- Use `<Sequence>` to place elements later in the video (has `from` and `durationInFrames` props)
- Use `<Series>` for displaying multiple elements after another
- Use `<TransitionSeries>` from `@remotion/transitions` for transitions between sequences

## Key APIs

- `useCurrentFrame()` - get current frame number
- `useVideoConfig()` - get fps, durationInFrames, height, width
- `interpolate(frame, [inputRange], [outputRange], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'})` - animate values over time
- `spring({fps, frame, config: {damping: 200}})` - spring-based motion (animates 0 to 1)
- `random('seed')` - deterministic randomness (returns 0-1). Never use Math.random()

## Rendering

- Render video: `npx remotion render MyComp`
- Render still: `npx remotion still MyComp`
- Use `bunx` instead of `npx` on this machine (npm not available)

## Lambda rendering

Videos can be rendered in the cloud using AWS Lambda. See https://www.remotion.dev/docs/lambda/setup for setup.

## This project's scripts

- `bun run dev` - start Remotion Studio (live preview at http://localhost:3000)
- `bun run build` - bundle the project
