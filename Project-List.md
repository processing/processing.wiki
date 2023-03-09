Welcome! This page contains a list of ideas and how you can help contribute to the [Processing Foundation's](https://processingfoundation.org/) work on [Processing](https://processing.org), [p5.js](http://p5js.org), [Processing for Android](http://android.processing.org/), [processing.py](http://py.processing.org) (and other Python implementations, [p5py](https://p5.readthedocs.io) and [py5](https://py5coding.org/)), and/or [Processing for ARM](https://pi.processing.org).

For all of our projects, it's incredibly important that things are kept as simple and user-friendly as possible. Our work is not for developers, it's for people who are less familiar with code, and/or just want to get things done. We're far less interested in features to make the environments more powerful for advanced users than we are in features that make it easier to handle tasks that are common for a wide range of our audience.

In addition to this list, we track specific bugs and enhancements via github issues:
* [Processing](https://github.com/processing/processing/issues) / [Processing documentation](https://github.com/processing/processing-docs/issues)
* [p5.js](https://github.com/processing/p5.js/issues) / [p5.js documentation](https://github.com/processing/p5.js-website/issues), [p5.js web editor](https://github.com/processing/p5.js-web-editor)
* [Processing for Android](https://github.com/processing/processing-android/issues)
* [processing.py](https://github.com/jdf/processing.py/issues) / [processing.py documentation](https://github.com/kazimuth/processing-py-site/issues)

In particular, you might take a look through all of the issues tagged "enhancement" or "help wanted" in the [Processing4](https://github.com/processing/processing4/issues?q=is%3Aissue+is%3Aopen+label%3A%22Help+Wanted%22%2C%22Enhancement%22+), and [p5.js](https://github.com/processing/p5.js/issues?q=is%3Aissue+is%3Aopen+label%3A%22Help+Wanted%22%2C%22Enhancement%22+) repos.

## Summer 2023 (WIP)

The Processing Foundation works each summer with students who are interested in contributing to open source. 

Processing is participating again in [Google Summer of Code](https://summerofcode.withgoogle.com/) for 2023. Here is how to apply.
* [Google Summer of Code website](https://summerofcode.withgoogle.com/)
* [Processing Foundation GSoC Page](https://summerofcode.withgoogle.com/programs/2023/organizations/processing-foundation)
* [Processing Forum](https://discourse.processing.org/c/summer-of-code) for guidance on developing proposals
* [Application and Eligibility](https://summerofcode.withgoogle.com/get-started/) - Applications for GSoC contributors
open March 20 to April 4 2023

_**If you have questions about an idea or need guidance on forming your proposal, please post to the [Processing Forum](https://discourse.processing.org/c/summer-of-code). This is the best way to get feedback and develop your idea. This makes it possible for everyone to learn from your questions and contribute their thoughts.**_

### Previous year GSOC reports
The Processing Foundation participated in GSoC from 2011-2015 and 2017-2021. To get a sense of the kinds of project we work on via GSOC, take a look at these reports.

* [GSOC 2022 wrap-up post](https://medium.com/@ProcessingOrg/google-summer-of-code-2022-wrap-up-post-cb64caa840f0?source=rss------programming-5)
* [Processing Foundation articles about GSoC (pre-2022)](https://medium.com/processing-foundation/pfgsoc/home)
* [GSOC 2021 wrap-up post](https://medium.com/processing-foundation/wrap-up-post-of-all-2021-google-summer-of-code-projects-d3bcb8713ebb)
* [GSOC 2020 wrap-up post](https://medium.com/processing-foundation/google-summer-of-code-2020-wrap-up-post-14dd16d4e9be)
* [GSOC 2019 wrap-up post](https://medium.com/processing-foundation/google-summer-of-code-2019-wrap-up-post-3478323bb0ea)
* [GSOC 2018 wrap-up post](https://medium.com/processing-foundation/2018-google-summer-of-code-grand-wrap-up-post-c13a5ea449e8)
* [GSOC 2017 wrap-up post](https://medium.com/@ProcessingOrg/2017-google-summer-of-code-grand-wrap-up-post-16680b1438db)
* [Processing Foundation GSOC Page](https://processingfoundation.org/advocacy/google-summer-of-code)
* [Archived GSOC 2014](http://shiffman.net/2014/11/01/gsoc-2014/)
* [Archived GSOC 2013](http://shiffman.net/2013/09/24/gsoc/)

# Projects Table of Contents

- [Project ideas](#project-ideas)
  - [🌸 p5.js](#-p5js)
    - [Resolve Issues / Fix Bugs on `Area:Core` Issues  (High Priority!)](#resolve-issues--fix-bugs-on-areacore-issues--high-priority)
    - [Resolve Issues / Fix Bugs on `Area:Image` Issues  (High Priority!)](#resolve-issues--fix-bugs-on-areaimage-issues--high-priority)
    - [Resolve Issues / Fix Bugs on `Area:Typography` Issues  (High Priority!)](#resolve-issues--fix-bugs-on-areatypography-issues--high-priority)
    - [Resolve Issues / Fix Bugs on `Area:Events` Issues  (High Priority!)](#resolve-issues--fix-bugs-on-areaevents-issues--high-priority)
    - [Resolve Issues / Fix Bugs on `Area:Color` Issues  (High Priority!)](#resolve-issues--fix-bugs-on-areacolor-issues--high-priority)
    - [Improve Friendly Error System (FES) and documentation (High Priority!)](#improve-friendly-error-system-fes-and-documentation-high-priority)
    - [Improving p5.js WebGL/3D functionality (High Priority!)](#improving-p5js-webgl3d-functionality-high-priority)
    - [Support `beginContour`/`endContour` in p5.js WebGL mode (High Priority!)](#support-begincontourendcontour-in-p5js-webgl-mode-high-priority)
    - [Support shader-based filters in p5.js (High Priority!)](#support-shader-based-filters-in-p5js-high-priority)
    - [Add the ability to create `p5.Geometry` using existing drawing commands (High Priority!)](#add-the-ability-to-create-p5geometry-using-existing-drawing-commands-high-priority)
    - [Expanding p5.js accessible outputs (High Priority!)](#expanding-p5js-accessible-outputs-high-priority)
    - [Web Accessibility on p5js.org and documentation (High Priority!)](#web-accessibility-on-p5jsorg-and-documentation-high-priority)
    - [Imagining new screen-reader accessible p5.js canvas descriptions using machine learning (Medium Priority!)](#imagining-new-screen-reader-accessible-p5js-canvas-descriptions-using-machine-learning-medium-priority)
    - [Continued development of p5.js Teach page (Low Priority!)](#continued-development-of-p5js-teach-page-low-priority)
    - [Continued development of p5.js Showcase (Low Priority!)](#continued-development-of-p5js-showcase-low-priority)
    - [Improve p5.xr library (Low Priority!)](#improve-p5xr-library-low-priority)
    - [Addon Library Development (Low Priority!)](#addon-library-development-low-priority)
  - [💕 p5.js Web Editor](#-p5js-web-editor)
    - [Mobile/Responsive Design Implementation](#mobileresponsive-design-implementation)
    - [Asset Uploading Improvements](#asset-uploading-improvements)
    - [Internationalization and Localization](#internationalization-and-localization)
    - [Add Ability to Make Sketches Private](#add-ability-to-make-sketches-private)
    - [Accessibility](#accessibility)
    - [Contributor Experience Improvements](#contributor-experience-improvements)
    - [Adding Test Coverage](#adding-test-coverage)
  - [💙 Processing](#-processing)
    - [Friendlier Error Messages for Processing](#friendlier-error-messages-for-processing)
    - [Improving the Library Contribution Workflow for Processing](#improving-the-library-contribution-workflow-for-processing)
    - [Cross-platform mobile dev in Dart (Flutter mode)](#cross-platform-mobile-dev-in-dart-flutter-mode)
    - [Update the Shader mode for Processing4](#update-the-shader-mode-for-processing4)
    - [Processing VSCode Plugin (TBD)](#processing-vscode-plugin-tbd)
    - [Custom browser protocol support (TBD)](#custom-browser-protocol-support-tbd)
    - [Export from PDE to native Java project (TBD)](#export-from-pde-to-native-java-project-tbd)
    - [Improve accessibility of the Processing.org website (TBD)](#improve-accessibility-of-the-processingorg-website-tbd)
    - [Development Environment: Processing Language Server (TBD)](#development-environment-processing-language-server-tbd)
    - [Unity Processing Library (TBD)](#unity-processing-library-tbd)
    - [Library Development (TBD)](#library-development-tbd)
  - [🤖 Processing for Android](#-processing-for-android)
    - [Kotlin support (Android Mode)](#kotlin-support-android-mode)
    - [Game controller library (Android Mode)](#game-controller-library-android-mode)
    - [Updated sound/video libraries (Android Mode)](#updated-soundvideo-libraries-android-mode)
    - [New VR library (Android Mode)](#new-vr-library-android-mode)
    - [AR image markers (Android Mode)](#ar-image-markers-android-mode)
    - [Other Android ideas](#other-android-ideas)
      - [APDE updates](#apde-updates)
      - [Processing for Android website translations](#processing-for-android-website-translations)
      - [New Processing for Android tutorials](#new-processing-for-android-tutorials)
  - [🐍 Processing Python](#-processing-python)
    - [Native Python and Processing (p5py)](#native-python-and-processing-p5py)
    - [Processing for Python 3.8+ with JPype (py5)](#processing-for-python-38-with-jpype-py5)
      - [Develop and Organize py5 Example Code](#develop-and-organize-py5-example-code)
  - [🦅 Swift Processing](#-swift-processing)
    - [Tutorial / Example Content](#tutorial--example-content)
    - [Library Development](#library-development)
- [👷‍♀️ Ongoing Projects](#️-ongoing-projects)
  - [Processing](#processing)
    - [OpenGL Ideas](#opengl-ideas)
    - [Libraries](#libraries)
    - [Tools for the Processing Development Environment (PDE)](#tools-for-the-processing-development-environment-pde)
    - [Smaller, Isolated Projects and Fixes](#smaller-isolated-projects-and-fixes)

# Project ideas

> ⚠ IMPORTANT ⚠ Please note that some of the projects below are listed as **TBD** (to be done). This means they are not yet finalized and may not have an available mentor. 
> 
> If you are still interested in proposing a project marked as TBD, please make sure to reach out on [the Processing Foundation forum](https://discourse.processing.org/c/summer-of-code/26) to check if a mentor will be available for that project before submitting a proposal. This will increase your chances of success and ensure that you have the support you need during the program.

## 🌸 p5.js

[p5.js](http://p5js.org) is a JavaScript library that starts with the original goal of Processing, to make coding accessible for artists, designers, educators, beginners, and reinterprets this for today's web. Using the original metaphor of a software sketchbook, p5.js has a full set of drawing functionality. However, you’re not limited to your drawing canvas, you can think of your whole browser page as your sketch! p5.js has addon libraries that make it easy to interact with other HTML5 objects, including text, input, video, webcam, and sound. p5.js is a new interpretation of Processing, not an emulation or port, and it is in active development.

_**When proposing p5.js projects, please read through our [access statement](https://github.com/processing/p5.js/blob/main/contributor_docs/access.md) and be sure to include in your proposal an explanation of how your project will expand access. There are a number of [open issues on GitHub](https://github.com/processing/p5.js/issues). Any of these could be packaged together as a GSoC proposal for a project. We recommend selecting several issues that are in one area of the project. ⚠️GSoC p5.js proposals addressing the existing issues will be given high priority.⚠️**_

### Resolve Issues / Fix Bugs on `Area:Core` Issues  (High Priority!)
We highly recommend selecting several open issues tagged with "[`Area:Core`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3AArea%3ACore)" and packaging them together as a GSoC proposal, eg. [Issue #3156](https://github.com/processing/p5.js/issues/3156): Confusion between .elt and .canvas.

* **Expected Outcomes:** Improvement of p5.js `Area:Core` code and documentation
* **Skills Required:** JavaScript, familiarity with Github or version control
* **Possible Mentors:** Kenneth Lim, Nick Briz, TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Resolve Issues / Fix Bugs on `Area:Image` Issues  (High Priority!)
We highly recommend selecting several open issues tagged with "[`Area:Image`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3AArea%3AImage)" and packaging them together as a GSoC proposal, eg. [Issue #4535](https://github.com/processing/p5.js/issues/4535): Capture starts with wrong dimensions + get() on demand pauses it.

* **Expected Outcomes:** Improvement of p5.js `Area:Image` code and documentation
* **Skills Required:** JavaScript, familiarity with Github or version control
* **Possible Mentors:** Caleb Foss, So Sun Park, TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Resolve Issues / Fix Bugs on `Area:Typography` Issues  (High Priority!)
We highly recommend selecting several open issues tagged with "[`Area:Typography`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3AArea%3ATypography)" and packaging them together as a GSoC proposal, eg. [Issue #3354](https://github.com/processing/p5.js/issues/3354): Support 'justified' alignment as an option for textAlign.

* **Expected Outcomes:** Improvement of p5.js `Area:Typography` code and documentation
* **Skills Required:** JavaScript, familiarity with Github or version control
* **Possible Mentors:** Kevin Yeh, TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Resolve Issues / Fix Bugs on `Area:Events` Issues  (High Priority!)
We highly recommend selecting several open issues tagged with "[`Area:Events`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3AArea%3AEvents)" and packaging them together as a GSoC proposal, eg. [Issue #4223](https://github.com/processing/p5.js/issues/4223): Mouse/touch event handling bug.

* **Expected Outcomes:** Improvement of p5.js `Area:Events` code and documentation
* **Skills Required:** JavaScript, familiarity with Github or version control
* **Possible Mentors:** Kenneth Lim
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Resolve Issues / Fix Bugs on `Area:Color` Issues  (High Priority!)
We highly recommend selecting several open issues tagged with "[`Area:Color`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3AArea%3AColor)" and packaging them together as a GSoC proposal, eg. [Issue #5654](https://github.com/processing/p5.js/issues/5654): Issue with color blending when there is alpha involved.

* **Expected Outcomes:** Improvement of p5.js `Area:Color` code and documentation
* **Skills Required:** JavaScript, familiarity with Github or version control
* **Possible Mentors:** Nick Briz, TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Improve Friendly Error System (FES) and documentation (High Priority!)
The Friendly Error System (FES) aims to lower barriers to debugging, especially for people new to p5js. It generates helper messages that explain common errors in simple English and provide a link that guides users to an appropriate reference. You can read more about p5.js Friendly Error System in this [contributor doc](https://github.com/processing/p5.js/blob/main/contributor_docs/friendly_error_system.md).This project would involve improving the FES code and documentation. This might mean things like:

1. Resolve Issues / Fix Bugs on [`Friendly Errors`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3A%22Friendly+Errors%22) Issues  (High Priority!): We highly recommend selecting several open issues tagged with "[`Friendly Errors`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3A%22Friendly+Errors%22)" and packaging them together as a GSoC proposal
2. New FES features (Low priority!): Proposing and implementing new features, including adding [a new language translation](https://github.com/processing/p5.js/issues/3390) to the FES. 

* **Expected Outcomes:** Improvement of p5.js FES and documentation
* **Skills Required:** JavaScript, familiarity with Github or version control
* **Possible Mentors:** Alm Chung, Nick Briz
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Improving p5.js WebGL/3D functionality (High Priority!)
This project would involve extending the 3D API and adding to the general functionality, performance, clarity of documentation, and usability for p5's 3D API. Here are some example project ideas that might be feasible:
* **Resolve Issues / Fix Bugs on [`Area:WebGL`](https://github.com/processing/p5.js/issues?q=is%3Aissue+is%3Aopen+webgl+label%3Aarea%3Awebgl) Issues  (High Priority!)**: We highly recommend selecting several open issues tagged with "[`Area:WebGL`](https://github.com/processing/p5.js/issues?q=is%3Aissue+is%3Aopen+webgl+label%3Aarea%3Awebgl)" and packaging them together as a GSoC proposal
* **Support for image-based lighting:** Coming up with positions and colors and falloffs for 3D lighting is very time-consuming. If one could use an image of an environment, it would allow people to quickly add cohesive, natural lighting to their 3D scenes. (Resources: [[1]](https://learnopengl.com/PBR/IBL/Diffuse-irradiance), [[2]](https://learnopengl.com/PBR/IBL/Specular-IBL))
* **Experimental shader building library:** Right now, `updatePixels()` is an easy-to-learn way to make pixel based effects. Unfortunately, these start to slow down on large canvases. Shaders have the potential to run much more smoothly, but since they are a completely separate language, they are comparatively hard to learn. Do you have ideas on how to make shaders easy to get started with? While they may never be as easy as editing `pixels`, can we get it closer? Proof-of-concept ideas can be prototyped in a library for p5.

These are just examples to help kickstart the creative process but we welcome project proposals that suggest alternate ideas for what might signify a major improvement to p5's 3D functionality. In addition to implementing the code functionality, a successful project would also address documentation, updated examples, and unit tests. You can learn more about the [current WebGl architecture](https://github.com/processing/p5.js/blob/master/contributor_docs/webgl_mode_architecture.md).

* **Expected Outcomes:** Implementation of expanded functionality or performance improvement for WebGL mode, updated documentation, and tests
* **Skills Required:** JavaScript, experience with WebGL or GL programming, familiarity with Github or version control
* **Possible Mentors:** Dave Pagurek, Adam Ferriss, Austin Slominski, So Sun Park
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, advanced

### Support `beginContour`/`endContour` in p5.js WebGL mode (High Priority!)

In p5's 2D mode, one can use `begin`/`endContour()` to draw shapes with holes in them, such as the glyphs of fonts. [This currently is not implemented in WebGL mode.](https://github.com/processing/p5.js/issues/5946) Inside the WebGL rendering system, libtess is already used to turn complex shapes into triangles for rendering in `beginShape(TESS)` mode, but p5 does not yet provide users with a way to give libtess shapes with inner contours.

* **Expected Outcomes:** Implementation of `beginContour` and `endContour` that works with WebGL's `beginShape` modes
* **Skills Required:** JavaScript, experience with WebGL or GL programming, familiarity with Github or version control
* **Possible Mentors:** Dave Pagurek
* **Expected Size of Project:** 175 hours
* **Difficulty:** intermediate

### Support shader-based filters in p5.js (High Priority!)

Currently, p5's filters work by looping through each pixel on the screen. [By using shaders, each pixel can be calculated in parallel, speeding up filters significantly.](https://github.com/processing/p5.js/issues/4820) With more students learning from home on modest hardware, this will help make this functionality more accessible. In Processing Java, [one can call `filter()` with a custom shader.](https://processing.org/reference/filter_.html) Adding p5 support for this would allow for easy-to-share and easy-to-integrate visual effects, and let us replace our current set of filters with [faster, shader-based implementations.](https://github.com/aferriss/p5jsShaderExamples/tree/gh-pages/4_image-effects)

* **Expected Outcomes:** Implementation of `filter(yourShader)`, and time permitting, integration of [existing shader implementations of existing filters](https://github.com/aferriss/p5jsShaderExamples)
* **Skills Required:** JavaScript, experience with WebGL or GL programming, familiarity with Github or version control
* **Possible Mentors:** Dave Pagurek, Adam Ferriss, Austin Slominski
* **Expected Size of Project:** 350 hours
* **Difficulty:** advanced

### Add the ability to create `p5.Geometry` using existing drawing commands (High Priority!)
When you draw shapes in p5 using `beginShape`/`endShape`, all the shape data is processed every frame. Unfortunately, this can slow down sketches on mobile and on other more modest hardware. Builtin shapes and imported 3D models create and reuse `p5.Geometry` for efficiency, and using it can speed up sketches significantly (e.g. from [4fps](https://editor.p5js.org/davepagurek/sketches/Pi1MOzCFR) to [60fps](https://editor.p5js.org/davepagurek/sketches/yhw5_lUsM).) [If we provide a way to create these that is as easy to use as `beginShape`](https://github.com/processing/p5.js/issues/5393), sketches will be able to run on more people's computers and more people will be able to access them. [We have a proof-of-concept library to test this idea out](https://github.com/davepagurek/p5.buildGeometry) which could be integrated into p5.

* **Expected Outcomes:** Implementation of methods to create
* **Skills Required:** JavaScript, experience with WebGL or GL programming, familiarity with Github or version control
* **Possible Mentors:** Dave Pagurek, Adam Ferriss, Austin Slominski
* **Expected Size of Project:** 350 hours
* **Difficulty:** intermediate/advanced


### Expanding p5.js accessible outputs (High Priority!)
We would like to build on the current [accessibility infrastructure](https://p5js.org/contributor-docs/#/web_accessibility) and expand on sketch outputs that are accessible by screen reader users. Support in any of the following areas is desired: improve description function outputs, add a feature to allow easy download of canvas graphics as SVG (for creating tactile graphics & other manipulatives), support whole canvas meaning-making by including information about the relationships between shapes (improve library generated grid output to better represent shape areas and shape overlapping), and/or extend library-generated descriptions to 3D graphics. This is an exciting learning opportunity as we expect that regardless of interest all participants will write unit tests and document accessibility functions in contributor docs, test accessibility functions and make decisions based on user experiences. We highly recommend selecting several open issues tagged with "[`Area:Accessibility`](https://github.com/processing/p5.js/issues?q=is%3Aopen+is%3Aissue+label%3AArea%3AAccessibility)" and packaging them together as a GSoC proposal.(High Priority!)
* **Expected Outcomes:** Updated p5.js accessibility functions & well documented new accessibility functions
* **Skills Required:** JavaScript, HTML, GitHub version control & user testing. If interested in 3D graphics and accessibility, WebGL experience is required. 
* **Possible Mentors:** Claire Kearney-Volpe, Caleb Foss, and TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate or advanced

### Web Accessibility on p5js.org and documentation (High Priority!)
We would like to continue the push for accessibility within the p5.js project and community. The most promising approaches are to continue to adapt documentation to use p5.js core accessibility functions, revise accessibility of tutorials and learn examples of p5 website to use accessibility functions, write tutorials, as well as test, refine, and document the new alt-text features
* **Expected Outcomes:** Updated p5js.org tutorials, documentation, and learn examples. Accessibility audit of the p5 website.
* **Skills Required:** JavaScript, HTML, CSS, communication skills
* **Possible Mentors:** Claire Kearney-Volpe, Caleb Foss, and TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** beginner or intermediate

### Imagining new screen-reader accessible p5.js canvas descriptions using machine learning (Medium Priority!)
We want to explore how existing machine learning frameworks could help create a prototype or add-on to p5.js with functions that generate screen-reader-accessible descriptions of canvas graphics.  This will be a more experimental project where we explore the accuracy and limitations of current ML frameworks to create screen-reader-accessible library-generated descriptions. 
* Expected Outcomes: A prototype of p5.js accessibility functions that create screen-reader accessible descriptions of the canvas
* Skills Required: JavaScript, HTML, GitHub version control & user testing.
* Possible Mentors: Claire Kearney-Volpe, and TBD
* Expected Size of Project: Either 175 or 350 hours
* Difficulty: intermediate or advanced

### Continued development of p5.js Teach page (Low Priority!)
We launched the [Teach page](https://p5js.org/teach/) on the p5.js website in 2020. This project would involve updating and continuing to develop this teaching resource page. This means reaching out to educators for existing teaching syllabi and slides or inviting them to make new ones, adding more materials of teaching p5.js with different skill levels, organizing teaching resources with different themes (like 'First p5.js assignment for beginners'), and adding them to the p5.js website.
* **Expected Outcomes:** Update of p5js.org Teach page, with a focus on enhancing the following, but not limited to: 1) accessibility to teaching resources, 2) teacher & learner engagements (e.g. teach case [submission form](https://docs.google.com/forms/d/e/1FAIpQLSei8yHX2BROMnMQeZT_tsSXJOH13TPRG6CB4GVHH1oL1hzkZg/viewform)), 3) workflow for maintenance among and beyond Teach page stewards ([@Gracia-zhang](https://github.com/Gracia-zhang), [@SarveshLimaye](https://github.com/SarveshLimaye))
* **Possible Mentor:** Inhwa Yeom, and TBD
* **Skills Required:** JavaScript, HTML, CSS, GitHub version control & user testing.
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, or advanced


### Continued development of p5.js Showcase (Low Priority!)
We recently launched a new [curated showcase](https://showcase.p5js.org/) on the p5.js website. This project would involve updating and continuing to develop this gallery. This means identifying and curating an artist list, finding their contact information, reaching out to them for existing examples or inviting them to make new ones, gathering and standardizing the files, and adding them to the p5.js website. It would also involve developing the showcase webpage with consideration for accessibility and interaction. It would be good to start by looking at the [write-up by Katie Chan](https://medium.com/processing-foundation/curating-the-p5-js-2021-showcase-by-theme-e9822b9b431f), [write-up by Ashley Kang](https://medium.com/processing-foundation/p5-js-showcase-4a3756528542) and the [write-up by Connie Liu](https://medium.com/processing-foundation/increasing-the-organization-and-scope-of-the-p5-js-showcase-7193ef558c5a), who worked on this over the past few summers. Think about ways you might extend the project by (1) developing the site and organizing the showcase GitHub workflow and repos, and (2) adding to the curation of examples. What criteria would you use for curating? How would you reach out to people? What is missing?
* **Expected Outcomes:** Updated set of p5.js examples for p5.js website showcase
* **Skills Required:** JavaScript, HTML, CSS, communication skills
* **Possible Mentors:** TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate, or advanced

### Improve p5.xr library (Low Priority!)
[p5.xr](https://github.com/stalgiag/p5.xr) is a library that makes it easy to create p5 sketches that use WebXR (AR & VR) functionality. This project is still in an early stage of development so you would be helping shape it in a fundamental way. The WebXR API and device/browser support is always changing with the promise of iOS support finally arriving in 2023. Currently, the project only supports VR on Android and VR Devices (Quest, Vive, etc). AR is limited to Android/Chrome devices. The project would benefit from new core features. Some examples: adding an anchor feature for AR, adding a tensorflow-based cross-browser image tracking feature, developing a new interaction feature for VR controllers, adding OVR Multiview support to VR mode, creating a 3D sound engine, or adding A11y features for XR. This list is in no way exhaustive so feel free to propose something that you are personally interested in even if you don't see it here. One note is that you should have access to a device that supports p5.xr in some capacity. [See device support here.](https://p5xr.org/#/quick-start/device-support)
* **Expected Outcomes:** Improvement to the p5.xr library through the implementation of additional features and/or performance enhancements.
* **Skills Required:** JavaScript, Github, Node, WebGL, GLSL
* **Possible Mentors:** Stalgia Grigg
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** advanced

### Addon Library Development (Low Priority!)
Is there something you think p5.js should do, but it currently doesn't?  p5.js can be extended through [add-ons](https://p5js.org/libraries/) and we're always looking for contributions. Past GSoC library projects include [extending p5 to work with maps](https://github.com/cvalenzuela/Mappa) and [interacting with  other microprocessors from within the browser](https://github.com/sarahgp/p5bots). More information on how to create addon libraries [here](https://github.com/processing/p5.js/blob/master/contributor_docs/creating_libraries.md)
* **Expected Outcomes:** A github repository with library code, examples, and documentation. 
* **Skills Required:** JavaScript, HTML, CSS, Github
* **Possible Mentors:** TBD
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate

## 💕 p5.js Web Editor


### Mobile/Responsive Design Implementation
Currently, there exists [designs](https://scene.zeplin.io/project/55f746c54a02e1e50e0632c3) for mobile/responsive views that have not yet been implemented. This project would consist of implementing a subset of these views.
* Should the focus be on sharing, editing, or both?
* What does a simplified version of the editor look like that works on mobile?
* What are iterative steps to get here?
* Offline mode could help with this.
* **Expected Outcomes**: Improved functionality of web editor on tablets and phones
* **Skills Required**: UX/UI Design, Javascript, HTML, React, Github
* **Possible Mentors**: Shuju Lin, TBD, Austin Slominski
* **Difficulty**: Intermediate

### Asset Uploading Improvements
The web editor supports the usage of images, videos, and other assets. There are a few open tickets to improve this workflow:
* [p5.js-web-editor#375](https://github.com/processing/p5.js-web-editor/issues/375) - upload files by dragging them anywhere in the editor
* [p5.js-web-editor#673](https://github.com/processing/p5.js-web-editor/issues/673) - upload a folder of assets
* [p5.js-web-editor#387](https://github.com/processing/p5.js-web-editor/issues/387) - upload files by entering a url
* bugfixes, including [p5.js-web-editor#377](https://github.com/processing/p5.js-web-editor/issues/377), [p5.js-web-editor#403](https://github.com/processing/p5.js-web-editor/issues/403), [p5.js-web-editor#496](https://github.com/processing/p5.js-web-editor/issues/496), [p5.js-web-editor#645](https://github.com/processing/p5.js-web-editor/issues/645)
* **Expected Outcomes**: Improved asset uploading workflow
* **Skills Required**: JavaScript, HTML, React, CSS, Github
* **Possible Mentors**: Rachel Lim, Austin Slominski
* **Difficulty**: Intermediate

### Internationalization and Localization 
Currently the p5.js website supports translations for Spanish and Simplified Chinese; however, the web editor includes no translations. This project would add the framework for adding internationalization, and add the mostly finished translations for Spanish.
* **Expected Outcomes**: Integration of a React internationalization library, and addition of one translation
* **Skills Required**: JavaScript, HTML, React, Github
* **Possible Mentors**: Rachel Lim
* **Difficulty**: Intermediate

### Add Ability to Make Sketches Private
Captured as [processing/p5.js-web-editor#91](https://github.com/processing/p5.js-web-editor/issues/91). Currently, all projects are public. This project would allow users to make sketches private if they chose. A possible advanced feature could authorize certain users to see a sketch.
* **Expected Outcomes**: a public/private switch for all sketches
* **Skills Required**: JavaScript, HTML, CSS, Github
* **Possible Mentors**: Rachel Lim
* **Difficulty**: Intermediate

### Accessibility
* Reviewing current state of application for keyboard users
* Reviewing functionality with p5.accessibility library
* Color contrast review (there are some open issues)
* **Possible Mentors**: TBD
* **Difficulty**: Intermediate


### Contributor Experience Improvements
* Design principles document, as reference [p5.js design principles](https://github.com/processing/p5.js/edit/master/developer_docs/design_principles.md)
* Issue label management
* Developer/Designer Outreach
* File Structure Documentation
* **Difficulty**: Easy to Intermediate

### Adding Test Coverage
Currently the framework exists for adding tests, using [Enzyme](https://airbnb.io/enzyme/) and [Jest](https://jestjs.io/). This is a great project as it would make contributing to the web editor easier, and is self-contained and modular, which makes it easy for a variety of skill levels to work on it.
* **Expected Outcomes**: Testing files added to web editor repository
* **Skills Required**: JavaScript, HTML, CSS, Github
* **Possible Mentors**: Rachel Lim
* **Difficulty**: Intermediate



## 💙 Processing

Processing is a flexible software sketchbook and a language for learning how to code. Since 2001, Processing has promoted software literacy within the visual arts and visual literacy within technology. There are tens of thousands of students, artists, designers, researchers, and hobbyists who use Processing for learning and prototyping.

Processing has a extensive community of users, with 250,000 unique users every month and up to 30,000 people using Processing every day, yet our [contribution team](https://github.com/processing/processing4/graphs/contributors) is comparatively tiny! This is to say, by joining the Google Summer of Code program and contributing to Processing, you can make a huge difference in the experience of thousands of users, many of whom are exploring programming for the first time.

For more information on how to contribute to the Processing project, read our [Contribution guidelines](https://github.com/processing/processing4/blob/main/CONTRIBUTING.md).

### Friendlier Error Messages for Processing
The goal of this project is to improve the error messages for Processing, making it more user-friendly, similar to the p5.js Friendly Error System (FES). The [current system for catching and rewriting error messages](https://github.com/processing/processing4/blob/main/java/src/processing/mode/java/preproc/PreprocessIssueMessageSimplifier.java) in Processing could be more expansive and this project aims to address that.
* **Expected Outcomes:** An improved error messaging system in Processing that is more user-friendly and provides more informative error messages.
* **Skills Required:** Knowledge of Java and some technical writing ability.
* **Possible Mentor:** Sam Pottinger
* **Expected Size of Project:** 175 hours
* **Difficulty:** Intermediate

### Improving the Library Contribution Workflow for Processing
This project aims to improve the library contribution workflow for Processing by automating the deployment of documentation and making it more accessible for contributors. The new library contribution process will be based on the [Gradle-based library template](https://github.com/codeanticode/processing-library-template-gradle) contributed by Andres Colubri.
* **Expected Outcomes:** Upon completion of the project, the library contribution process will be streamlined and modernized, with automated deployment of library documentation to GitHub Pages and a more accessible process for submitting libraries for review. The [library contribution documentation](https://github.com/processing/processing/wiki/Library-Overview) should be updated to reflect those changes, including a migration guide to help library creators move from the old [Ant-based template](https://github.com/processing/processing-library-template).
* **Skills Required:** Knowledge of GitHub Workflows, and GitHub Pages. Familiarity with JavaDoc and Gradle are a plus.
* **Possible Mentors:** Elie Zananiri
* **Expected Size of Project:** 175 hours
* **Difficulty:** Intermediate

### Cross-platform mobile dev in Dart (Flutter mode)
This could build upon the [proof-of-concept Dart package](https://github.com/codeanticode/p5.dart) by Andres Colubri that implements a few functions from the Processing API.
* **Expected Outcomes:**
   * A github repository with code, examples, and documentation.
   * Packaging and release of mode via the Processing contributions manager 
* **Skills Required:** Dart Development
* **Possible Mentors:** Andonaq Grozdani
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** advanced

### Update the Shader mode for Processing4
* A [mode to code GLSL shaders in the PDE](https://github.com/Izza11/shader-mode) was created by [Izza Tariq](https://github.com/Izza11) but it hasn't been updated to work with Processing4.
* **Expected Outcomes:**
   * A Pull Request or github repository with library code, examples, and documentation.
   * Packaging and release of library via the Processing contributions manager 
* **Skills Required:** Java Development
* **Possible Mentors:** Izza Tariq, Andres Colubri
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate

### Processing VSCode Plugin (TBD)
Based on the early Language Server Support

### Custom browser protocol support (TBD)

### Export from PDE to native Java project (TBD)

### Improve accessibility of the Processing.org website (TBD)


### Development Environment: Processing Language Server (TBD)
The Processing Development Environment (PDE) is currently built in Java, using custom components that make use of Java's “Swing” library, which is even more outdated now than when it was first released. Long-term we are considering moving to a JavaScript-based solution for the UI portions that would **1)** Open up more people to contribute to its further development, **2)** Provide better support for building the UI, **3)** Have more visually consistent cross-platform results, and **4)** Provide other ways to make the PDE available. In order for this to happen, we have created a [Processing Language Server](https://github.com/processing-language-server/LS4P) (Still in Beta) that allows for sophisticated integration with existing code editors like VSCode, Atom, etc. This project primarily focused on taking the code from the [Processing 4 repository](https://github.com/processing/processing4) and reworking the [Java Mode classes](https://github.com/processing/processing4/tree/master/java/src/processing/mode/java) to update the existing [LS4P](https://github.com/processing-language-server/LS4P), this can also involve some performance improvements and architectural changes on LS4P. Currently, LS4P only supports Core Java Mode classes, we would love to see it getting extended to other Modes and contributed libraries as well.
* **Expected Outcomes:** Improvements on existing Processing Language Server .i.e., [LS4P](https://github.com/processing-language-server/LS4P).
* Skills Required: Java, TypeScript, Good Debugging skills and some experience with trees (in specific AST (Abstract Syntax Tree)) and Parsers would be most welcome.
* **Possible Mentors:** Ben Fry, Casey Reas
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** Intermediate / Advanced.

### Unity Processing Library (TBD)
This project aims to create a library/package in Unity that allows users to create scripts in a Processing-like language. This should be achieved by creating a new implementation of the Processing API in C#.
* **Expected Outcomes:** Upon completion of the project, users will be able to write Processing scripts in Unity and utilize the functionality offered by the Processing API in combination with Unity's scripting API.
* **Skills Required:** Strong understanding of C#, experience with Unity, and knowledge of the Processing language and API.
* **Possible Mentors:** TBD
* **Expected Size of Project:** 175 hours
* **Difficulty:** Advanced

### Library Development (TBD)
Is there something you think Processing should do, but it currently doesn't?  Processing can be extended through [libraries](https://processing.org/reference/libraries/) and we're always looking for contributions.  Instructions for building libraries are here on the [GitHub wiki](https://github.com/processing/processing/wiki). Past GSoC library projects include an [Image Processing Library to Ease Differentiation of Colors for People with Colorblindness](https://medium.com/@ProcessingOrg/image-processing-library-to-ease-differentiation-of-colors-for-people-with-colorblindness-cc550f0670e0) and [Kinect v2 Processing library for Windows](http://codigogenerativo.com/kinectpv2/).
* **Expected Outcomes:**
   * A github repository with library code, examples, and documentation.
   * Packaging and release of library via the Processing contributions manager 
* **Skills Required:** Java Development
* **Possible Mentors:** 
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate

## 🤖 Processing for Android

### Kotlin support (Android Mode)
Many Android developers have moved to the [Kotlin language](https://kotlinlang.org/) since Google actively started promoting Kotlin as an alternative to Java. A GSoC project adapted the Android mode to support Kotlin, and released it as its own [separate mode](https://github.com/processing-for-kotlin). Finding ways to continue supporting this mode or even integrating it back into the Android mode could help bring Android developers who prefer Kotlin into Processing.
* **Expected Outcomes:**
   * A pull request to the Processing for Android repository with code, examples, and documentation.
* **Skills Required:** Java/Kotlin Development
* **Possible Mentors:** Aditya Rana
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate or advanced

### Game controller library (Android Mode)
The Android SDK includes an [API](https://developer.android.com/develop/ui/views/touch-and-input/game-controllers) to support input from game controllers, either bluetooth connected like the [8BitDo Zero 2](https://www.8bitdo.com/zero2/) or built-in such as those found in Android handhelds like the [Anbernic RG353V](https://anbernic.com/products/rg353v-rg353vs) or [Retroid Pocket 3+](https://www.goretroid.com/en-de/products/retroid-pocket-3-handheld-retro-gaming-system-1). It would be convenient to expose this API through a new library for the Android mode that uses Processing conventions for input events.
* **Expected Outcomes:**
   * A GitHub repository with code, examples, and documentation.
* **Skills Required:** Java/Kotlin Development
* **Possible Mentors:** Andres Colubri
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate or advanced

### Updated sound/video libraries (Android Mode)
Work has been done at various points in time to seamlessly support video and sound in the Android mode:
[Processing-video-android](https://github.com/omerjerk/processing-video-android) library by Mohammad Umair
[Cassette library](https://github.com/shlomihod/cassette) (sound)
[Android port of Processing’s sound library](https://github.com/processing/processing-android/tree/sound) (branch in official’s processing-android repo)
However, none of these projects have been updated recently, so it would be very important if some effort could be put into creating some supported and up-to-date set of libraries for video and sound.
* **Expected Outcomes:**
   * A GitHub repository with code, examples, and documentation.
* **Skills Required:** Java/Kotlin Development
* **Possible Mentors:** Andres Colubri
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** intermediate or advanced

### New VR library (Android Mode)
As noted in [this issue](https://github.com/processing/processing-android/issues/723), the VR library in the Android mode is currently broken because Google stopped maintaining the original Google VR SDK. Google created a new SDK to support VR but in a much more limited fashion with the [Cardboard SDK for Android NDK](https://developers.google.com/cardboard/develop/c/quickstart), but using this SDK would require a substantial amount of work to make it accessible through the mode so it can replicate the functionality offered by the VR library.
* Expected Outcomes:
   * A GitHub repository with code, examples, and documentation.
* Skills Required: Java/Kotlin Development
* Possible Mentors: Andres Colubri
* Expected Size of Project: Either 175 or 350 hours
* Difficulty: intermediate or advanced

### AR image markers (Android Mode)
Image markers are an important feature of AR applications, and Google’s ARCore [supports them](https://developers.google.com/ar/develop/augmented-images). It should not be too difficult to add this into the AR library.
* **Expected Outcomes:**
   * A GitHub repository with code, examples, and documentation.
* **Skills Required:** Java/Kotlin Development
* **Possible Mentors:** Andres Colubri
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** beginner or intermediate

### Other Android ideas

#### APDE updates
APDE (Android Processing Development Environment) is a quite popular Processing IDE for creating and running sketches on Android devices (more than 100K downloads on [Google Play](https://play.google.com/store/apps/details?id=com.calsignlabs.apde&pli=1)). It would be neat to work with APDE’s author to make sure it remains in sync with the latest version of the mode and core libraries.

#### Processing for Android website translations
The Processing for Android [website](https://android.processing.org/) is available at this moment in Spanish and English, so translations into other languages are needed. The Android mode's UI is in English, but recent work has been made recently to put all the message strings in a [separate language file](https://github.com/processing/processing-android/blob/master/mode/languages/mode.properties) to facilitate translation of the UI into other languages.

#### New Processing for Android tutorials
Currently, the website includes a number introductory tutorials on a range of topics (installation, sensors, VR), but we need new tutorials bridging the gap from simple applications to more advanced topics.

## 🐍 Processing Python

### Native Python and Processing (p5py)
We have started work on [a native (C Python) version of
Processing](https://github.com/p5py/p5). While it doesn't have the
advantage of library support that we get from the current Jython-based
implementation, it opens up other ways to extend Processing with
Python's syntax, features (numpy, scipy), and considerable base of
support. This has been developed by Abhik Pal, Arihant Parsoya, Mark Zhang and Tushar Gupta
during the Google Summer of Code 2017, 2018, 2019, 2020 and 2022. We hope to make
additional progress in 2023.

* **Expected Outcomes:** Add missing features to bring it on par with
  Processing (Java) API, performance improvements and optimizations
  especially on Mac/Linux, code examples and documentation. In
  particular, we would like to focus work on:
 
  * Skia was integrated as an experimental backend renderer [(Work Report)](https://github.com/p5py/p5/blob/master/project-wrapups/summer-fellow-2022-wrapup/tushar-processing-summer-fellow-2022-product-work-report.md) which can now be used to implement the missing APIs for 2D sketches.
  * Refactor whole docs to update examples for new API changes and missing doc examples for Skia Renderer. [(Integrating Skia milestone)](https://github.com/p5py/p5/milestone/4)
  * Improving font support.
  * Investigate porting popular Processing libraries to p5py. For
    instance, adding video and audio support, GUI support using tkinter, etc. You can refer to p5.js ecosystem for ideas.
  * Fixing existing [issues](https://github.com/p5py/p5/issues)
  * Adding type-hints for the library
  * Adding a unit testing suite for each module
  * Any other ideas are also welcome!

* **References:**
    * [p5py](https://github.com/p5py/p5)
    * Google Summer of Code work reports:
    [2017](https://abhikpal.github.io/blog/2017/08/27/p5-google-summer-of-code-progress-report),
    [2018](https://p5.readthedocs.io/en/latest/releasenotes/0.5.0.html),
    [2019](https://p5.readthedocs.io/en/latest/releasenotes/0.6.0.html),
    [2020](https://p5.readthedocs.io/en/latest/releasenotes/0.7.0-0.7.1.html),
    [2022](https://p5.readthedocs.io/en/latest/releasenotes/0.8.x.html)


* **Skills Required:** Python, OpenGL
* **Possible Mentors:** Tushar Gupta ([@tushar5526](https://github.com/tushar5526))
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** advanced

### Processing for Python 3.8+ with JPype (py5)

[py5](https://py5coding.org/) is a new version of Processing for Python 3.8+. It makes the Java Processing jars available to the CPython interpreter using [JPype](https://github.com/jpype-project/jpype). It can do just about everything Processing can do, except with Python instead of Java code.

The goal of py5 is to create a new version of Processing that is integrated into the Python ecosystem. Built into the library are thoughtful choices about how to best get py5 to work with other popular Python libraries such as numpy or Pillow.

#### Develop and Organize py5 Example Code

* Expected Outcomes:
  * Provide py5 example code to users through the py5 Thonny Extension plugin. This project idea has two parts:
    * Add an interface to the Thonny extension plugin that has similar functionality as the Processing PDE’s example code interface
    * Organize and expand upon the existing py5 example code to create a comprehensive collection of example code for coders of all skill levels
* Skills Required: Python coding & basic knowledge of py5
* Possible Mentors: [@villares](http://github.com/villares) & [@hx2A](http://github.com/hx2A)
* Expected Size of Project: Either 175 or 350 hours
* Difficulty: Intermediate

* **References:**
  * [py5 official documentation](https://py5coding.org/)
  * [Large collection of Processing Python mode examples being converted to py5](https://github.com/villares/py5examples/tree/processing-python-mode-examples/examples-from-Processing-Python-mode)

## 🦅 Swift Processing

Swift Processing is an iOS Swift Package that brings the joy of Processing into the world of Swift iOS. It aspires to demystify the app development experience and give creative coders the ability to create their own experiences on the iPhone.

### Tutorial / Example Content

Swift Processing is in its early stages of development and would benefit from more tutorial and example content being created to showcase what can be accomplished using the package. 

* **Requirements:** Access to Mac hardware suitable for iOS development
* **Skills Required:** Swift
* **Possible Mentors:** [TBD]
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** Beginner / Intermediate 


### Library Development 

Swift Processing is in its early stages of development and has a growing set of issues being organized through GitHub. https://github.com/jjkaufman/SwiftProcessing/issues 

Additionally, beginner friendly abstractions for native iOS APIs could be created within Swift Processing to give creative coders new tools in the sketch environment. https://developer.apple.com/documentation

* **Requirements:** Access to Mac hardware suitable for iOS development
* **Skills Required:** iOS Development 
* **Possible Mentors:** [TBD]
* **Expected Size of Project:** Either 175 or 350 hours
* **Difficulty:** Beginner / Intermediate 


# 👷‍♀️ Ongoing Projects

## Processing

### OpenGL Ideas
* Central repository of shaders, ideally linked with the editor. We could also incorporate support for a shader interoperability spec, such as the [Interactive Shader Format](https://www.interactiveshaderformat.com/), which would allow Processing users to share shaders with other applications for creation of interactive graphics. 
* A new shader tutorial. The [original PShader tutorial](http://web.archive.org/web/20210417130804/https://processing.org/tutorials/pshader/) by Andres Colubri was not included on the new website because it wasn't up to date.
* An advanced shader tutorial following the introductory one is also needed.
* A library for advanced shaders (lighting, geometry, tessellation), that handles the low-level stuff. Right now it is possible to create geometry or tessellation shaders by using the [GL3/GL4 API](https://github.com/codeanticode/pshader-experiments/blob/master/TerrainTess/GL4Shader.pde), but would be nice if that could be handled automatically by this hypothetical library. Also integration with the repository suggested above would be neat.
* A library to do calculations on the GPU using the OpenCL API. This library could work in coordination with the OpenGL renderers to allow handling large particles systems, very complex dynamic meshes, etc. A prototype OpenCL library for an early Processing 2.0 alpha release, which implemented traer.physics solvers with OpenCL kernels, is available [here](https://code.google.com/p/clphysics/).

### Libraries
* Is there something you think Processing should do, but it currently doesn't?  Processing can be extended through [Libraries](http://processing.org/reference/libraries/) and we're always looking for contributions.  Instructions for building libraries are here on the [GitHub wiki](https://github.com/processing/processing/wiki).
* The libraries that allow Processing to communicate with the MS Kinect could use work and updating. See: includes [openkinect](https://github.com/shiffman/OpenKinect-for-Processing).
* The [Toxiclibs](https://github.com/shiffman/toxiclibs) has been updated for Processing 3, but there is work that could be done to fix bugs, improve documentation and examples, and keep aligned with [toxiclibs.js](http://haptic-data.com/toxiclibsjs/).

### Tools for the Processing Development Environment (PDE)
* There's an [extensive list of potential tools](https://github.com/processing/processing/wiki/Tool-Ideas) on the Processing Wiki that are waiting to be programmed. Instructions for building tools are here on the [GitHub wiki](https://github.com/processing/processing/wiki/Tool-Overview).
    
### Smaller, Isolated Projects and Fixes
There are a number of smaller projects that could be handled by someone who doesn't necessarily want to dive all the way in to the code. Often these are isolated things that we've just never had the time to get around to. We track many of these with the [help label](https://github.com/processing/processing/issues?q=is%3Aopen+is%3Aissue+label%3Ahelp). Please help!