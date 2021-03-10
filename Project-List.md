Welcome! This page contains a list of ideas and how you can help contribute to the [Processing Foundation's](https://processingfoundation.org/) work on [Processing](https://processing.org), [p5.js](http://p5js.org), [Processing for Android](http://android.processing.org/), [processing.py](http://py.processing.org), and/or [Processing for ARM](https://pi.processing.org).

For all of our projects, it's incredibly important that things are kept as simple and user-friendly as possible. Our work is not for developers, it's for people who are less familiar with code, and/or just want to get things done. We're far less interested in features to make the environments more powerful for advanced users than we are in features that make it easier to handle tasks that are common for a wide range of our audience.

In addition to this list, we track specific bugs and enhancements via github issues:
* [Processing](https://github.com/processing/processing/issues) / [Processing documentation](https://github.com/processing/processing-docs/issues)
* [p5.js](https://github.com/processing/p5.js/issues) / [p5.js documentation](https://github.com/processing/p5.js-website/issues), [p5.js web editor](https://github.com/processing/p5.js-web-editor)
* [Processing for Android](https://github.com/processing/processing-android/issues)
* [processing.py](https://github.com/jdf/processing.py/issues) / [processing.py documentation](https://github.com/kazimuth/processing-py-site/issues)

In particular, you might take a look through all of the [issues tagged enhancement](https://github.com/processing/processing/issues?labels=enhancement&page=1&state=open) as well as those [tagged help](https://github.com/processing/processing/issues?q=is%3Aopen+is%3Aissue+label%3Ahelp) in any of our repos.

## Summer 2021

The Processing Foundation works each summer with students who are interested in contributing to open source. Processing is participating again in [Google Summer of Code](https://summerofcode.withgoogle.com/) for 2021. Here is how to apply.
* [Google Summer of Code website](https://summerofcode.withgoogle.com/)
* [Processing Foundation GSoC Page](https://summerofcode.withgoogle.com/organizations/6670663730855936/)
* [Processing Forum](https://discourse.processing.org/c/summer-of-code) for guidance on developing proposals
* [Application and Eligibility](https://summerofcode.withgoogle.com/get-started/) - Applications open March 29, 2021 at 14:00 (Eastern Daylight Time).

_**If you have questions about an idea or need guidance on forming your proposal, please post to the [Processing Forum](https://discourse.processing.org/c/summer-of-code). This is the best way to get feedback and develop your idea. This makes it possible for everyone to learn from your questions and contribute their thoughts.**_

### Previous year GSOC reports
The Processing Foundation participated in GSoC from 2011-2015 and 2017-2020. To get a sense of the kinds of project we work on via GSOC, take a look at these reports.

* [All Processing Foundation articles about GSoC](https://medium.com/processing-foundation/pfgsoc/home)
* [GSOC 2020 wrap-up post](https://medium.com/processing-foundation/google-summer-of-code-2020-wrap-up-post-14dd16d4e9be)
* [GSOC 2019 wrap-up post](https://medium.com/processing-foundation/google-summer-of-code-2019-wrap-up-post-3478323bb0ea)
* [GSOC 2018 wrap-up post](https://medium.com/processing-foundation/2018-google-summer-of-code-grand-wrap-up-post-c13a5ea449e8)
* [GSOC 2017 wrap-up post](https://medium.com/@ProcessingOrg/2017-google-summer-of-code-grand-wrap-up-post-16680b1438db)
* [Processing Foundation GSOC Page](https://processingfoundation.org/advocacy/google-summer-of-code)
* [Archived GSOC 2014](http://shiffman.net/2014/11/01/gsoc-2014/)
* [Archived GSOC 2013](http://shiffman.net/2013/09/24/gsoc/)

## p5.js

[p5.js](http://p5js.org) is a JavaScript library that starts with the original goal of Processing, to make coding accessible for artists, designers, educators, beginners, and reinterprets this for today's web. Using the original metaphor of a software sketchbook, p5.js has a full set of drawing functionality. However, you’re not limited to your drawing canvas, you can think of your whole browser page as your sketch! p5.js has addon libraries that make it easy to interact with other HTML5 objects, including text, input, video, webcam, and sound. p5.js is a new interpretation of Processing, not an emulation or port, and it is in active development.

### + Bug Fixes
There are a number of [open issues on GitHub](https://github.com/processing/p5.js/issues). Any of these could be packaged together as a proposal for a project. We recommend selecting several issues that are either of a similar skill level or in one domain/area of the project.

### + Internationalization improvements
Currently the p5.js website supports translations for Spanish and Simplified Chinese. We are also in the process of adding [Korean](https://github.com/processing/p5.js-website/tree/korean) and [Hindi](https://github.com/processing/p5.js-website/tree/hindi). Any of these could use updated translations for sections of the text. [This page gives an overview of the translation process.](https://github.com/processing/p5.js-website/blob/master/contributor_docs/i18n_contribution.md) Alternatively, a student might propose adding another language that is not currently supported. We are more likely to accept proposals that develop currently supported languages because we'd like to get these to full implementation before adding others. Please note: GSOC requires that projects involve code development, so proposals should not be for text translation only. For example, you might propose improvements to the i18n engine or website, editor, or documentation build process.
* Expected Outcomes: Update of p5js.org translations, or addition of a new language
* Skills Required: Fluency in a second language besides English, JavaScript, familiarity with Github or version control
* Difficulty: beginner, intermediate, or advanced

### + Continued development of p5.js Showcase
We recently launched a new [curated showcase](https://p5js.org/showcase/) [showcase code](https://github.com/processing/p5.js-website/tree/showcase) on the p5.js website. This project would involve updating and continuing to develop this gallery. This means identifying and curating an artist list, finding their contact information, reaching out to them for existing examples or inviting them to make new ones, gathering and standardizing the files, and adding them to the p5.js website. It would also involve developing the showcase webpage with consideration for accessibility and interaction. It would be good to start by looking at the [write-up by Ashley Kang](https://medium.com/processing-foundation/p5-js-showcase-4a3756528542) who began this project last summer. Think about ways you might extend the project by (1) developing the site, and (2) adding to the curation of examples. What criteria would you use for curating? How would you reach out to people? What is missing?
* Expected Outcomes: Updated set of p5.js examples for p5.js website showcase
* Skills Required: JavaScript, HTML, CSS, communication skills
* Possible Mentors: Lauren Lee McCarthy, Kate Hollenbach
* Difficulty: beginner, intermediate, or advanced

### + Improving p5.js WebGL/3D functionality
This project would involve extending the 3D API and adding to the general functionality, performance, clarity of documentation, and usability for p5's 3D API. An example of a project that fits this would be a refactoring of the WebGL rendering pipeline so that multiple materials can be applied to geometry simultaneously. This just an example to help kickstart the creative process but we welcome project proposals that suggest alternate ideas for what might signify a major improvement to p5's 3D functionality. 
In addition to implementing the code functionality, a successful project would also address documentation, updated examples, and unit tests.
You can learn more about the [current WebGl architecture](https://github.com/processing/p5.js/blob/master/contributor_docs/webgl_mode_architecture.md) and [see all open issues](https://github.com/processing/p5.js/issues?q=is%3Aissue+is%3Aopen+webgl+label%3Aarea%3Awebgl).
* Expected Outcomes: Implementation of expanded functionality or performance improvement for WebGL mode, updated documentation, and tests
* Skills Required: JavaScript, experience with WebGL or GL programming, familiarity with Github or version control
* Possible Mentors: TBD
* Difficulty: intermediate, advanced

### + Improve p5.js unit tests
Currently, p5.js has a number of [unit tests](https://github.com/processing/p5.js/blob/master/contributor_docs/unit_testing.md) that are run when the library is built. This project would start with a survey to understand which areas are in need of unit tests and which are sufficiently covered. Then the student would implement the needed tests. They may post issues for some sections of missing tests to invite the contributor community to help in completing the unit test coverage. This project would also ideally include a tutorial covering the basics of unit testing for p5.js and how to write and add them, so new contributors can learn how.
* Expected Outcomes: More complete unit test coverage, p5.js unit testing tutorial
* Skills Required: JavaScript, familiarity with Github or version control
* Possible Mentors: TBD
* Difficulty: intermediate, advanced

### + Improve Friendly Error System (FES) and documentation
The Friendly Error System (FES) is a system designed to help new programmers with common user errors as they get started learning. It catches common beginning errors and provides clear language and links to help a user resolve the error. This project would involve improving the FES code and documentation. This might mean things like updating the [FES developer doc](https://github.com/processing/p5.js/blob/master/contributor_docs/friendly_error_system.md), adding comments inline to [the code](https://github.com/processing/p5.js/blob/master/src/core/error_helpers.js), and proposing and implementing new features. Another big goal we have is to [add internationalization/localization to the FES](https://github.com/processing/p5.js/issues/3390) so error messages may be given in different languages.
* Expected Outcomes: Improvement of p5.js FES and documentation
* Skills Required: JavaScript, familiarity with Github or version control
* Possible Mentors: TBD
* Difficulty: intermediate, advanced

### + Improve Test Coverage in [p5.Sound](https://github.com/processing/p5.js-sound/) library
Unit tests can be fun! [Test coverage](https://github.com/processing/p5.js-sound/tree/master/test) in p5.sound could be improved. If we can improve the test coverage, this will make the library much more sustainable. We may also want to make updates to our testing framework to make it more fun and easy to write and run tests.
* Expected Outcomes:
  - We have improved [documentation](https://github.com/processing/p5.js-sound/wiki/Contribute#testing) for how to write tests for p5.sound
  - We can track test coverage
  - We can write tests in ES6
  - Test coverage improves by x %
  - Tests run on every pull request in a headless browser
* Skills Required: Audio / Digital Signal Processing, JavaScript, unit tests
* Possible Mentors: Jason Sigal
* Difficulty: intermediate

### + Use ES6 Import and Classes in [p5.Sound](https://github.com/processing/p5.js-sound/) library
- p5.sound library is defining classes using the ES5 prototype approach. p5.js has updated to use `class` introduced in ECMAScript 6, and p5.sound should do the same.
- p5.sound library is using Asynchronous Module Definition (AMD) with require/define. p5.js has updated to use ECMAScript 6 modules, and p5.sound should do the same.
* Skills Required: ES5 and ES6
* Possible Mentors: Jason Sigal
* Difficulty: intermediate

### + p5.sound: Improve & Normalize Documentation & API
- Many p5.sound classes implement the same method, such as `.amp` to modify amplitude, and have shared properties such as an `output` `GainNode`. How might we utilize prototypal inheritance and/or composition to make the p5.sound API more consistent and easier to modify?
- Currently, we have a separate documentation block for every implementation of the .amp method. This makes it difficult to update our documentation and keep it consistent from one class to the next. How can we simplify our documentation so that when we want to change it, we only need to update it in one place?
* Skills Required: ES5 and ES6, JSDoc
* Possible Mentors: Jason Sigal
* Difficulty: intermediate


### + Create p5 Music examples - interactive and generative
Assist with the development of interactives and code examples for the upcoming online book The Code of Music, based on the [class taught at NYU ITP](https://luisaph.github.io/the-code-of-music-grad-fall-2019/)
* Expected outcomes: 
  - Develop interactives that illustrate musical concepts, and examples of how to manipulate them in code
  - Publish a subset of examples on the p5.js website under the category of Music
  - Investigate integrating Tone.js with p5 more seamlessly. This might mean creating a lightweight wrapper for Tone.
* Skills Required: JavaScript
* Possible Mentors: Luisa Pereira
* Difficulty: intermediate

### + Code Slang-p5.js library
Is a library that uses slang to code. This project is in the beginning stages of its development. You would be helping shape the beta version of this library. You can see more about the concept here: http://unoseistres.com/work/talks-and-presentations/    
* Expected Outcomes: Creating the first set of slang functions accompanied with examples. Developing the code logic for the library.
* Skills Required: JavaScript, familiarity with Github or version control
* Possible Mentors: Sharon De La Cruz
* Difficulty: intermediate

### + Improve p5.xr library
[p5.xr](https://github.com/stalgiag/p5.xr) is a library that makes it easy to create p5 sketches that use WebXR (AR & VR) functionality. This project is still in an early stage of development so you would be helping shape it in a fundamental way. Some ideas for how you could improve it: adding an anchor API for AR, developing a series of examples & tutorials, expanding the documentation, improving the automated testing, or create a way for people to easily report device support. That list is in no way exhaustive so feel free to propose something that you are personally interested in. One note is that you should have access to a device that supports p5.xr in some capacity. [See device support here.](https://p5xr.org/#/quick-start/device-support)
* Expected Outcomes: Improvement to the p5.xr library through the implementation of additional features, new documentation, or added examples
* Skills Required: JavaScript, familiarity with Github or version control
* Possible Mentors: Stalgia Grigg
* Difficulty: intermediate or advanced

### + Addon Library Development
Is there something you think p5.js should do, but it currently doesn't?  p5.js can be extended through [add-ons](https://p5js.org/libraries/) and we're always looking for contributions. Past GSoC library projects include [extending p5 to work with maps](https://github.com/cvalenzuela/Mappa) and [interacting with  other microprocessors from within the browser](https://github.com/sarahgp/p5bots). More information on how to create addon libraries [here](https://github.com/processing/p5.js/blob/master/contributor_docs/creating_libraries.md)
* Expected Outcomes: A github repository with library code, examples, and documentation. 
* Skills Required: JavaScript, HTML, CSS, Github
* Possible Mentors: Daniel Shiffman
* Difficulty: intermediate

## p5.js Web Editor

The [p5.js Web Editor](editor.p5js.org) is an online platform for creating, editing, and sharing p5.js sketches. It was created three years ago, with a public release the fall of 2018, and currently in active development. [Here is the p5.js web editor github repository.](https://github.com/processing/p5.js-web-editor)

### + Adding Test Coverage
Currently the framework exists for adding tests, using [Enzyme](https://airbnb.io/enzyme/) and [Jest](https://jestjs.io/). This is a great project as it would make contributing to the web editor easier, and is self-contained and modular, which makes it easy for a variety of skill levels to work on it.
* Expected Outcomes: Testing files added to web editor repository
* Skills Required: JavaScript, HTML, CSS, Github
* Possible Mentors: Cassie Tarakajian
* Difficulty: intermediate

### + Internationalization
Currently the p5.js website supports translations for Spanish and Simplified Chinese; however, the web editor includes no translations. This project would add the framework for adding internationalization, and add the mostly finished translations for Spanish.
* Expected Outcomes: Integration of a React internationalization library, and addition of one translation
* Skills Required: JavaScript, HTML, React, Github
* Possible Mentors: Cassie Tarakajian
* Difficulty: intermediate

### + Mobile/Responsive Design Implementation
Currently, there exists [designs](https://scene.zeplin.io/project/55f746c54a02e1e50e0632c3) for mobile/responsive views that have not yet been implemented. This project would consist of implementing a subset of these views.
* Expected Outcomes: Improved functionality of web editor on tablets and phones
* Skills Required: JavaScript, HTML, React, CSS, Github
* Possible Mentors: Cassie Tarakajian
* Difficulty: intermediate

### + Asset Uploading Improvements
The web editor supports the usage of images, videos, and other assets. There are a few open tickets to improve this workflow:
* [p5.js-web-editor#375](https://github.com/processing/p5.js-web-editor/issues/375) - upload files by dragging them anywhere in the editor
* [p5.js-web-editor#673](https://github.com/processing/p5.js-web-editor/issues/673) - upload a folder of assets
* [p5.js-web-editor#387](https://github.com/processing/p5.js-web-editor/issues/387) - upload files by entering a url
* bugfixes, including [p5.js-web-editor#377](https://github.com/processing/p5.js-web-editor/issues/377), [p5.js-web-editor#403](https://github.com/processing/p5.js-web-editor/issues/403), [p5.js-web-editor#496](https://github.com/processing/p5.js-web-editor/issues/496), [p5.js-web-editor#645](https://github.com/processing/p5.js-web-editor/issues/645)
* Expected Outcomes: Improved asset uploading workflow
* Skills Required: JavaScript, HTML, React, CSS, Github
* Possible Mentors: Cassie Tarakajian
* Difficulty: intermediate

### Library Management
One of the oldest tickets, [p5.js-web-editor#4](https://github.com/processing/p5.js-web-editor/issues/4) allows users to upload and manage different libraries as part of their sketches.
* Expected Outcomes: A UI for managing library dependencies
* Skills Required: JavaScript, HTML, React, CSS, Github
* Possible Mentors: Cassie Tarakajian
* Difficulty: advanced

### + Other Ideas
- code refactoring and clean up
- implementing design changes

## Processing

The desktop version of Processing has ~250-300,000 unique users each month. Daily, there are 25-30,000 people who make use of the PDE. We want to improve the experience those people have with the software, and need far more people than just the tiny team of contributors.

### + Finalize P2DX for general use on desktop and Android
A contributor has created an experimental OpenGL 2D rederer that is significantly faster than P2D, as discussed in this [GitHub issue](https://github.com/processing/processing/issues/5256). This renderer is called P2DX in the Android mode and has been included in recent version of the mode for early testing. It still needs better integration with the existing shader API, as it uses vertex data differently. See [this other issue](https://github.com/processing/processing-android/issues/565) for more details.
* Expected Outcomes: OpenGL renderer using Vulkan through LWJGL
* Skills Required: Java and OpenGL Development
* Possible Mentors: TBD
* Difficulty: advanced

### + Vulkan implementation of the OpenGL renderer
An experimental [LWJGL-based renderer](https://github.com/codeanticode/processing-openjdk/tree/lwjgl-renderer) has been developed and might be released alongside Processing 4. [LWJGL](https://www.lwjgl.org/) supports [Vulkan](https://en.wikipedia.org/wiki/Vulkan_(API)), the new cross-platform 3D graphics and computing API ([example code](https://github.com/LWJGL/lwjgl3-demos/tree/master/src/org/lwjgl/demo/vulkan)). The LWJGL renderer could be reimplemented using Vulkan, while keeping the same drawing API, for improved performance. 
* Expected Outcomes: OpenGL renderer using Vulkan through LWJGL
* Skills Required: Java Development, Vulkan, LWJGL
* Possible Mentors: TBD
* Difficulty: advanced

### + Development Environment: Processing Language Server
The Processing Development Environment (PDE) is currently built in Java, using custom components that make use of Java's “Swing” library, which is even more outdated now than when it was first released. Long-term we are considering moving to a JavaScript-based solution for the UI portions that would **1)** Open up more people to contribute to its further development, **2)** Provide better support for building the UI, **3)** Have more visually consistent cross-platform results, and **4)** Provide other ways to make the PDE available. In order for this to happen, we have created a [Processing Language Server](https://github.com/processing-language-server/LS4P) (Still in Beta) that allows for sophisticated integration with existing code editors like VSCode, Atom, etc. This project primarily focused on taking the code from the [Processing 4 repository](https://github.com/processing/processing4) and reworking the [Java Mode classes](https://github.com/processing/processing4/tree/master/java/src/processing/mode/java) to update the existing [LS4P](https://github.com/processing-language-server/LS4P), this can also involve some performance improvements and architectural changes on LS4P. Currently, LS4P only supports Core Java Mode classes, we would love to see it getting extended to other Modes and contributed libraries as well.

* Expected Outcomes: Improvements on existing Processing Language Server .i.e., [LS4P](https://github.com/processing-language-server/LS4P).
* Skills Required: Java, TypeScript, Good Debugging skills and some experience with trees (in specific AST (Abstract Syntax Tree)) and Parsers would be most welcome.
* Possible Mentors: Ben Fry, Casey Reas, [Syam Sundar K](mailto:k.syamsundar21@gmail.com).
* Difficulty: Intermediate / Advanced.

### + Library Development
Is there something you think Processing should do, but it currently doesn't?  Processing can be extended through [libraries](https://processing.org/reference/libraries/) and we're always looking for contributions.  Instructions for building libraries are here on the [GitHub wiki](https://github.com/processing/processing/wiki). Past GSoC library projects include an [Image Processing Library to Ease Differentiation of Colors for People with Colorblindness](https://medium.com/@ProcessingOrg/image-processing-library-to-ease-differentiation-of-colors-for-people-with-colorblindness-cc550f0670e0) and [Kinect v2 Processing library for Windows](http://codigogenerativo.com/kinectpv2/).
* Expected Outcomes:
   * A github repository with library code, examples, and documentation.
   * Packaging and release of library via the Processing contributions manager 
* Skills Required: Java Development
* Possible Mentors: Daniel Shiffman
* Difficulty: intermediate

## Processing for Android

### + Support for Kotlin Native 
Jetbrains is putting a significant amount of energy into this project which allows developers to compile Kotlin not only to the JVM but also to [LLVM-based backends](https://kotlinlang.org/docs/tutorials/native/mpp-ios-android.html). The Android community has already accepted [Kotlin](https://en.wikipedia.org/wiki/Kotlin_(programming_language)) as the de-facto language to develop in and major libraries are being ported to be multiplatform. Processing could be among those early adopters. The first step would be to migrate the Processing Android library to Kotlin. Then split the Android specific logic from plain Java. Next, restructure to a [multiplatform library](https://play.kotlinlang.org/hands-on/Introduction%20to%20Kotlin%20Multiplatform/01_Introduction) with one platform implementation (JVM) and a common Kotlin interface. After that is done, an iOS platform implementation with stubbed methods could be added and gradually built out. This is a big project with risk involved using features that are still considered "experimental". The following code templates can be useful to get started with this project: [Kotlin Multiplatform Project (MPP) Processing library](https://github.com/sarahlensing/kotlin-mpp-processing-lib) and [Kotlin Multiplatform Project (MPP) Processing app](https://github.com/sarahlensing/kotlin-mpp-processing-app).

* Expected Outcomes: Kotlin multiplatform implementation of Processing for Android with some reasonable percentage of the APIs implemented on iOS 
* Skills Required: Kotlin, iOS development 
* Possible Mentors: Sarah Lensing	
* Difficulty: advanced technical

## Processing Python

### + Native Python and Processing (Priority)
We have started work on [a native (C Python) version of
Processing](https://github.com/p5py/p5). While it doesn't have the
advantage of library support that we get from the current Jython-based
implementation, it opens up other ways to extend Processing with
Python's syntax, features (numpy, scipy), and considerable base of
support. This has been developed by Abhik Pal and Arihant Parsoya
during the Google Summer of Code 2017, 2018, and 2019. We hope to make
additional progress in 2020.

* Expected Outcomes: Add missing features to bring it on par with
  Processing (Java) API, performance improvements and optimizations
  especially on Mac/Linux, code examples and documentation. In
  particular we would like to focus work on:
 
  * Making syntax consistent with Processing. 
  * Improving OpenGL Rendering (Explore moving tessellation of shapes to
        OpenGL (similar to Processing Java)
  * Improving 3D support.
  * Improving font support.
  * Investigate porting popular Processing libraries to p5py. For
    instance, adding video and audio support.
  * Fixing existing [issues](https://github.com/p5py/p5/issues)
  * Any other ideas are also welcome!

* References:
    * [p5py](https://github.com/p5py/p5)
    * Google Summer of Code work reports:
    [2017](https://abhikpal.github.io/blog/2017/08/27/p5-google-summer-of-code-progress-report),
    [2018](https://p5.readthedocs.io/en/latest/releasenotes/0.5.0.html),
    [2019](https://p5.readthedocs.io/en/latest/releasenotes/0.6.0.html).

* Skills Required: Python, OpenGL
* Possible Mentors: Abhik Pal
* Difficulty: advanced

## Swift Processing

Swift Processing is an iOS Swift Package that brings the joy of Processing into the world of Swift iOS. It aspires to demystify the app development experience and give creative coders the ability to create their own experiences on the iPhone.

### Tutorial / Example Content

Swift Processing is in its early stages of development and would benefit from more tutorial and example content being created to showcase what can be accomplished using the package. 

* Requirements: Access to Mac hardware suitable for iOS development
* Skills Required: Swift
* Difficulty: Beginner / Intermediate 
* Possible Mentors: Jon Kaufman

### Library Development 

Swift Processing is in its early stages of development and has a growing set of issues being organized through GitHub. https://github.com/jjkaufman/SwiftProcessing/issues 

Additionally, beginner friendly abstractions for native iOS APIs could be created within Swift Processing to give creative coders new tools in the sketch environment. https://developer.apple.com/documentation

* Requirements: Access to Mac hardware suitable for iOS development
* Skills Required: iOS Development 
* Difficulty: Intermediate / Advanced
* Possible Mentors: Jon Kaufman


# Ongoing Projects

## Processing

### OpenGL Ideas
* Right now, editing of GLSL shaders is not supported by the PDE. An external tool allowing to code shaders side by side with the sketch code could be very useful and cool.
* Central repository of shaders, ideally linked with the editor. We could also incorporate support for a shader interoperability spec, such as the [Interactive Shader Format](https://www.interactiveshaderformat.com/), which would allow Processing users to share shaders with other applications for creation of interactive graphics. 
* An advanced shader tutorial following the introductory one [here](http://processing.org/tutorials/pshader/) is needed.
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

## Processing for Android

### Android Ideas
* Incorporate support for the Kotlin language, which is very popular among Android developers, either as part of the Android mode, or as a new mode.
* Translations: The Processing for Android [website](https://android.processing.org/) is available at this moment in Spanish and English, so translations into other languages are needed. The Android mode's UI is in English, but recent work has been made recently to put all the message strings in a [separate language file](https://github.com/processing/processing-android/blob/master/mode/languages/mode.properties) to facilitate translation of the UI into other languages.
* New tutorials: Currently, the website includes a number introductory tutorials on a range of topics (installation, sensors, VR), but we need new tutorials bridging the gap from simple applications to more advanced topics.
* Video/Media library for Processing Android? This would probably wrap the [media engine](http://developer.android.com/reference/android/media/package-summary.html) and [player](http://developer.android.com/reference/android/media/MediaPlayer.html) already available in Android. A former GSoC student developed a [video library](https://github.com/omerjerk/processing-video-android) for the Android mode, supports video playback and camera capture through OpenGL textures for good performance. Perhaps it can be continued/expanded. 