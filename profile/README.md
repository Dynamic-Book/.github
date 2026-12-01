# Dybo, dedicated, open hardware and software for education

A **Dy**namic **bo**ok for education

## Why Dybo?
Even in the 21st century, students and teachers still rely primarily on paper-and-pen environments, largely because of their ubiquity and immediate availability. While familiar, this setup contributes to heavy school bags, particularly in lower secondary education (*Secondary I*). Where digital tools are introduced, they are often cumbersome, fragmented, non-ubiquitous, or lacking interactivity, and frequently rely on closed-source software, generic hardware, and little local economic return.

The Dybo project combines dedicated software and hardware to bring practical efficiency, clarity, and agility to everyday teaching and learning, similar to how specialized digital tools have improved operations in other sectors.

Rather than adapting a generic computer to every task, Dybo focuses on a streamlined, purpose-built environment designed specifically for educational workflows, reliability, and ease of use.

## Key features
### Software
The Dybo application -- **DyboApp** -- supports both daily workflow organization and pedagogical work to reduce friction and anxiety for users, helping teachers and students focus on core tasks. Built in Smalltalk, DyboApp enables rapid prototyping, agile iteration, portability across hardware architectures, and transparent, step-by-step control by the user.

DyboApp runs on GNU/Linux, leveraging established open-source system components and third-party support.

* **Workflow & Context**[[1]](#footnotes)**.** This layer acts as the primary workspace for teachers and students. Its interconnected tools save time and adapt to the user's context/location (home, school, classroom), schedule, and collaborators.
* **Pedagogical.** Learning materials combine stylus-annotated PDF documents with **dynamic knowledge model** objects inserted when needed. Content is organized into topics and binders, and embedded models can come from existing script libraries, be used as-is, or be tailored by the user in Smalltalk.

Selected feature demonstrations:

* [The virtual binder](https://mamot.fr/@drgeo/113747392511892272)
* [Geometric tools](https://mamot.fr/@drgeo/115255434292314969)
* [AI-assisted creation of a timeline of historical events](https://mamot.fr/@drgeo/115400315017925601)
* [Annotating a model](https://mamot.fr/@drgeo/115355186936728652)
* [Additional demonstrations](https://mamot.fr/@drgeo/tagged/Dybo)

### Hardware
Dybo's target form factor mirrors a 210 × 297 mm textbook—roughly a 14.3-inch display, engineered for longevity and maintainability:
* Stylus handwriting on one or two displays (for instance, combining an e-ink screen and a color screen)
* RISC-V or ARM architectures
* Cylindrical battery cells
* Modular, easy-to-repair construction

An **interim Dybo** hardware setup will first validate the concept using prototypes built from off-the-shelf components.

## Why open and free?
Dybo is designed as a free and open hardware and software project so communities and institutions can adapt, inspect, update, repair, and assemble systems according to local needs.

Managing fleets of open systems is also more predictable over time, avoiding undocumented behaviors and hidden constraints often found in proprietary stacks. Openness further supports collaboration across individuals, schools, public institutions, and companies without the risk of unilateral privatization, allowing each contributor to participate in alignment with its own mission.

While Dybo spans both hardware and software, **DyboApp** can already be run on existing hardware—ideally GNU/Linux—to explore and evaluate its capabilities.

We welcome contributors with complementary expertise:

* **Educators and learners**, to test workflows in real settings and provide pedagogical feedback. **Teachers** play a key role in shaping digital course materials and dynamic knowledge models.
* **Software, OS, and hardware specialists**, to advance agile Smalltalk development[[2]](#footnotes), GNU/Linux system integration and fleet administration, and off-the-shelf prototyping for the interim Dybo.

[Read our documentation](https://github.com/Dynamic-Book/doc) and explore the [Dybo GitHub organization repositories](https://github.com/orgs/Dynamic-Book/repositories) to learn more.

## Community and governance
Dybo is built by contributors committed to open hardware, open software, and practical empowerment in education. Using Smalltalk as a development environment supports agile design for both end-user applications and dynamic knowledge models.

Our development approach[[3]](#footnotes) keeps tools learnable, inspectable, modifiable, and script-driven, giving users real agency over their digital working environment.

## Iterative development roadmap

Development and field validation follow an overlapping, iterative sequence designed to de-risk technical and pedagogical choices step by step:

* Develop the initial DyboApp prototype
* Run small-scale classroom trials with 1–2 teachers and iterate on DyboApp
* Build an interim Dybo prototype using off-the-shelf hardware
* Develop the dedicated Dybo operating system layer
* Expand classroom testing of DyboApp with roughly ten teachers and iterate
* Test the Dybo hardware/software prototype with 1–2 teachers and iterate on both layers
* Conduct a full-classroom pilot (around 30 students and teachers) combining hardware and software

##### Footnotes
[1] From Old English *bisignis* ('anxiety', related to *busy*), historically denoting an active occupation or state of being engaged in work.<br/>
[2] Smalltalk is inherently an agile programming language and live development environment.<br/>
[3] Grounded in Smalltalk and free/open software principles.