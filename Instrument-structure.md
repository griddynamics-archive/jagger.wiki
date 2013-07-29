# Scope
Main goal of the chapter to describe hierarchy of Jagger instrument and give short overview of all components involved.

# Instrument components overview
## Top level structure
### Instrument diagram
![Top level structure](https://drive.google.com/uc?export=download&id=0Bx47TRb7Nm4DQ1ZOaGNydkhLYzg)
### Blocks
Order of blocks is inverted on purpose to go from general to particular
**Blocks 4: Jagger:** Jagger is test engine which is compiled together with your test project. Jagger task is to start load test(s) defined by you, collect measurement results, monitor system under test parameters. Details [???]

**Blocks 3: Jagger settings:**

**Blocks 2: Test suite(s):** 

**Blocks 1: Custom component(s):** 

### Connections between blocks
**Blocks 1-2: Custom component(s) - Test suite(s):** Connection to custom classes to provide different actions can be included to XML files. For details see [[Custom component]]

**Blocks 2-3: Test suite(s) - Jagger settings:** Connection is defined by configuration name. 

Test suite(s) XML defines different test configurations. See description of `configuration` tag in [[Configuration files]].

In Jagger settings you can select what configuration to use by setting `chassis.master.session.configuration.bean.name` property equal to some defined configuration name. Details in [Properties](https://github.com/griddynamics/jagger/wiki/Configuration-properties).

**Blocks 3-4: Jagger settings - Jagger:** When Jagger is launched, properties file is passed as input argument (see how Jagger is launched in [[Getting Started]] section). Properties can be also defined with use of -D option.

**Blocks 4-5: Jagger - System under test:** All information about system under test connection is defined in Test suite(s) XML files (where to connect, how to connect, what information to transfer and monitor, what load to apply, etc.)
