![logo](./sandcastlexr.png)

# Home

## Table of Contents

[Introduction](#introduction)

[**Important: Browsers, Tooling and the Current State of WebXR**](#important-browsers-tooling-and-the-current-state-of-webxr)

[Architecture Overview](#architecture-overview)

[WebXR: General](#webxr-general)

[WebXR: Input](#webxr-input)

[Scene Navigation](#scene-navigation)

[State and Event Handling](#state-and-event-handling)

[Physics](#physics)

[Networking](#networking)

[Build Process/Asset Pipeline](#build-process--asset-pipeline)


[Contributing/TODO](#contributing--todo)

---
---



# Introduction

Sandcastle was created with the intent of enabling easy content creation for the Immersive Web. It does not and will never aim to replace [threejs](https://threejs.org) or [AFrame](https://aframe.io) - rather, it's a set of useful components and design choices that lend themselves to quick WebXR bootstrapping with powerful features, and aims to enable creators to jump into creating immersive content on the web without having to worry about things like XR Input event subscribing, transmitting WebRTC packets, manually implenting collision detection and so forth. Sandcastle is also inspired by the fearless, empowering creative spirit of [OpenFrameworks](http://openframeworks.cc/) and owes it and its creators a debt of gratitude.

Several design choices are made with the [**Webaverse**](https://webaverse.com/) Ecosystem in mind; for example, the renderer defaults to having a transparent background for easy AR-in-VR app creation by default. You can certainly use Sandcastle for any other purpose as well, but familiarizing your self with the Webaverse initiative is a good idea if you want to understand where Sandcastle comes from and the directions in which it intends to grow.

Sandcastle is firmly rooted in [threejs](https://threejs.org) and does not aim to offer to reinvent any wheels. Therefore if you're unfamiliar with threejs, understanding how that framework works will serve you greatly in onboarding on Sandcastle, too.

Additionally, if you have experience with a realtime 3D engine like Unity, UE4 or Godot you'll find that much of your thinking will translate well to Sandcastle. Indeed, it's created with those paradigms in mind and aims to mitigate the pains of onboarding to WebXR (and, indeed, Javascript) by providing familiar mental models as much as possible.

Sandcastle is _**very much**_ a work in progress and while best efforts will be made to keep this wiki up to date, some information here may change over time.

# Important: Browsers, Tooling and the Current State of WebXR

As of the time of writing, WebXR is a promising new standard for the immersive web that isn't without its growing pains. While eventual mainstream browser adoption is all but guaranteed, the current state of the art presents a few pitfalls and gotchas around experiencing WebXR content on the web. (This problem isn't unique to Sandcastle or any other library for that matter.) It's important to understand that hardware type, operating system and browser choice can all affect the chances of success and finding a path forward can sometimes be nontrivial. 

* As a good sanity check, before any WebXR work always verify you can run the [WebXR Samples](https://immersive-web.github.io/webxr-samples/) on your chosen platforms. These are the authoritative code samples of the spec - written by its authors - and if they don't work for you, chances are nothing else will, either.

## Desktop WebXR:
* As of the time of writing, Firefox only supports **WebVR**, the previous standard for spatial computing on the web, and will still _seem to_ support many WebXR experiences through polyfills that "translate" the code to WebVR. _This isn't a safe and future-proof practice_ and, as of the time of writing, you're probably better off using another browser.

* Chrome is [fairly advanced](https://caniuse.com/#feat=webxr) in its WebXR Support but not without hiccups. For example, lately support for the Oculus Runtime has been dropped in favor of the OpenXR Runtime which Oculus will roll out soon (but not now). As a result, using WebXR on latest Chrome/Desktop/Oculus currently requires launching Chrome with [specific flags](https://twitter.com/michaelhazani/status/1263615036146278405?s=20).

* [Metachromium](https://metachromium.com/) is a new spatial-first browser which enables not just WebXR but actual AR-in-VR (which Sandcastle defaults to enabling by providing transparent background in the renderer). Ecosystem-wise it's part of the [Webaverse](https://webaverse.com/) initiative. Iteration on Sandcastle projects with Metachromium is currently the most robust, hassle-free and effective means of working on WebXR I know. You can download it [here](https://github.com/webaverse/metachromium-bin) or joing the [Exokit Discord](https://discord.gg/9M8awV8) to request a free Steam key.

* Finally, Firefox and Chrome have a useful [WebXR Browser Extension](https://blog.mozvr.com/webxr-emulator-extension/) that provides the basic features of many of the popular headset currently on the market. Note that the implementation is partial and - in particular - input data is lacking/nonexistent. While you'll get headset and controller position, rotation and some events, you won't be able to simulate the Gamepad API (buttons/joysticks) and get false negatives if you poll for those.

## Mobile WebXR:
* Currently, WebXR works pretty much out of the box on the [Oculus Browser](https://developer.oculus.com/documentation/oculus-browser/) and [Firefox Reality](https://mixedreality.mozilla.org/firefox-reality/). It may work well on other mobile XR browsers as well - if you're interested in any particular combo of hardware, environment and browser, you're advised to look up _recent_ information about it as the state of WebXR is constantly in flux.

# Architecture Overview

If you're familiar with threejs, you're basically already familiar with Sandcastle. Aside from simple, hopefully intuitive modularization, a sandcastle app is essentially a WebXR-ready threejs app with a few extra features.

Sandcastle's fundamentally live in `src/components/engine/`. A good place to start grokking Sandcastle is `./src/components/engine/engine.js`. This is where the main render loop lives with updates every frame to the rendering, physics, networking and XR inputs, as well as _any_ function called `Update()` on any Scene object (note the **capital U in Update()**, to disambiguate your custom update methods from several update methods already built into ThreeJS).

Modifying this file directly is inadvisable - you can create your own Update() methods wherever you want and they'll get called every frame.

Beyond that, things live where you'll expect them. Physics in `physics.js`, XR Input in `xrinput.js`, a state manager and custom event handler in `state.js`. If you ever want to modify any inherent Sandcastle behavior (like rendering transparent backgrounds), the `./engine/` folder is the first place to look. 

`engine.js` also implements an "Engine Editor Camera" of the kind you'd expect in a game engine (for easy scene traversal when working on your app), and decides which scene is loaded into the app. It defaults to using `./src/scenes/defaultScene"`.

# WebXR: General
`./src/components/engine/util/SessionHandler.js` is a slight modification of threeJS's "VR Button", that handles graceful entry and exit out of WebXR. You certainly don't have to use it but as of the time of writing, most WebXR scenes do. 

The main modification `SessionHandler` adds to that button's functionality is calling the custom event `xrsessionstarted` on the state component, which in turn informs the `XRInput` component. 

# WebXR: Input

The main motivation in this component is providing out-of-the-box XR input functionality with an `XRInput` singleton that you can subscribe to for events and poll for gamepad (joystick/button) data. You'll note that it defaults to logging all input data to the console.

The following events can currently be subscribed to:

```javascript
XRInput.onSelectStart();
XRInput.onSelectEnd();
XRInput.onSelect();
XRInput.onSqueezeStart();
XRInput.onSqueezeEnd();
XRInput.onSqueeze();
XRInput.connected();
XRInput.disconnected();
```

The controllers and controllerGrips are available on `XRInput.controllers` and `XRInput.controllerGrips`. The former and latter are useful for different purposes - read more [here](https://threejs.org/docs/#api/en/renderers/webxr/WebXRManager.getControllerGrip). As a quick example of the differences, we poll gamepad data from XRInput.controllers, but use XRInput.controllerGrips to create controller RigidBodies. (You can find an example of gamepad data polling in the `debugOutput` method.) 
Again, it is recommended to work in your scene (or another component) and subscribe to methods / poll data from there, rather than in the engine's innards. 

# Scene Navigation

As mentioned, `engine.js` creates an edior engine component to make your life easier. If you're familiar with Unity/UE4 controls, you already know the drill: 
* Right click + WASDQE to move around the scene (Q/E move you up/down, respectively)
* Right click + shift + WASDQE move you twice as fast
* While moving, scroll wheel determines your movement speed 

The camera position and rotation persist over refreshes and hot reloads, to simulate the "game engine feel" and comfort as much as possible.

# State and Event Handling

## State 
You can maintain state however you want, but a global `state` singleton is available for you to import from `./src/components/engine/state.js`. Out of the box, you can query the following:

```javascript
// is an XR session currently in progress?
state.isXRSession 

// an easy "pause" toggle to pause physics updates and/or anything else you'd want to implement
state.isPaused 

// a reference to the current XR session
state.currentSession  

// physics debug view toggle
state.debugPhysics 
```

## Event Handling
Additionally, `state.js` contains a rudimentary event creation and handling system:

* `state.eventHandler.registerEvent("EVENTNAME")` to register a new event called `EVENTNAME`
* `state.eventHandler.dispatchEvent` to call the event
* `state.eventHandler.addEventListener("EVENTNAME", callback)` to subscribe to `EVENTNAME` with a callback function.

* You can see the event system being used to communicate between `sessionHandler.js` and `xrinput.js`. 
* Out of the box, you get `xrsessionstarted` and `xrsessionended` events which you can subscribe to anywhere. 

# Physics

Sandcastle implements an abstraction layer around [`cannonJS`](https://schteppe.github.io/cannon.js/) which lives in `src/components/engine/physics.js`. It's currently an early work in progress - for fancy stuff you can always utilize cannon directly. The main current call is:

`Physics.addBody(mesh, rbShape, mass = 1)`
* `mesh` is a threejs mesh to compute and create a rigidbody for 
* `rbShape` is the faux-enum Physics.RigidBodyType which can be:
* * `Physics.RigidBodyType.Box`
* * `Physics.RigidBodyType.Sphere`
* * `Physics.RigidBodyType.Plane`
* * `Physics.RigidBodyType.Cylinder`
* `mass` is the desired object mass, which defaults to 1.

Rigidbody dimensions will be autocomputed based on the mesh's bounding box.

For controller physics interaction, a separate method is called:

`Physics.addControllerRigidBody(controller)`

Which adds a _kinematic_ rigidbody that will update with the controller's position and rotation per frame.

The Physics component ships with a useful physics debugger, to enable you to see the RigidBodies in your scene. To use it, call `Physics.enableDebugger(scene)` (passing your app's scene). You can then switch the debugger on and off using ``Shift+` `` at any time. (You can change this binding in  `state.js`).

Physics implementation - and particularly networked physics - is still very much a work in progress. 

# Networking

Sandcastle implements Takahiro's [ThreeNetwork](http://takahirox.github.io/ThreeNetworkDemo/), an elegant and small networking library for threejs. In the implementation's foundation are WebRTC and a Firebase signaling server.
It is *not* intended for production or anything beyond simple shared user experiences, as the tradeoff is robust scalability and sound infrastructure for out-of-the-box ease-of-use. The main method is currently AddSharedObject() on any threejs scene object. A sample usage of the API:

```javascript
import { PeerConnection } from '../../engine/networking/PeerConnection'

...

const scene = new Scene();
const networking = new PeerConnection(scene);
```
Then, when you wish to add a shared object - for example, `MyObject`:

```javsacript
networking.remoteSync.addSharedObject(MyObject);

// don't forget to also call
scene.add(MyObject);
```
note that due to the nature of the component, shared objects can't be created until an initial connection has been made to the signaling server. Therefore it is a good practice to encapsulate your scene in an initiation function, then call it when the `peerconnected` event has been called, for example:

```javascript
import { Scene } from "three";
import { PeerConnection } from '../../engine/networking/PeerConnection'

...

const scene = new Scene();
const networking = new PeerConnection(scene);

scene.initGame = () =>
{
  // various scene setup actions
}

...

state.eventHandler.addEventListener("peerconnected", (e) =>
{
    scene.initGame();
});
```
You can look at `src/components/engine/networking/PeerConnection.js` to see what happens under the hood. For production-grade apps it's _highly_ recommend you substitute the given Firebase credentials which are shared among all who clone Sandcastle.

### Usage
on launch, a link to the shared experience appears at the bottom of the page. Anyone who opens the link has access to the same experience, with any components that have been called `addSharedObject()` on being shared.

See Takahiro's original repo for more information, and the `src/scenes/networkedTower/scene.js` for a simple example of using networked controllers. 

Streaming, further API clarification, docs: still very much a work in progress.

# Build Process / Asset Pipeline

Sandcastle aims to simplify the asset integration pipeline. It automatically compresses image textures and will eventually further enable usage of compression standards like Draco and BASIS. 
Your assets are automatically moved to relevant folders like `models` and `images`. During development, simply load files from a relative path (for example, `const image = require("./assets/clouds/image.jpg");` in your `scene.js`) and a webpack build process will take care of the rest come build time.

GLSL shaders deserve a special mention (as they always do, at least in my book): sandcastle can digest them easily. Simply `require` or `import` your `.glsl`, `.vs` or `.fs` file (make sure that the suffix is one of the above) and use it however you want. 

# Contributing / TODO

This is a project in its very early stages. You're highly encouraged to experiment with it, take it for a spin, build some cool WebXR with it and help make it better for everyone. Please submit issues for anything you come across that is less than ideal. A current, partial list of TODOs:

* XR Package Integration
* Expose more of CannonJS in the Physics API
* Simplify AV streaming in the Networking component
* Relocate physics to a web worker
* Tighter physics+networking integration
* More examples
* Video tutorials
* More thorough documentation with implementation examples