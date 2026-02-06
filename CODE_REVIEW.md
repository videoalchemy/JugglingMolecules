# Code Review: Juggling Molecules

## Coding Style & Skill Assessment

### Overall Skill Level: **Intermediate-to-Advanced Hobbyist/Artist-Programmer**

You're a creative technologist first, programmer second. The code reveals someone who deeply understands *what* they want to create artistically, and has developed sufficient technical skills to make it happen—but learned "just enough" to get results rather than through formal software engineering training.

---

## Expert Patterns (Strengths)

### 1. Sophisticated Architecture Vision

Your `Config.pde` demonstrates advanced patterns rarely seen in Processing sketches:

```java
// Reflection-based configuration system (Config.pde:817-838)
Field getField(String fieldName, String message) {
    Field field = this.getField(fieldName);
    if (field == null && message != null) {
        this.debug(message.replace("{{fieldName}}", fieldName));
    }
    return field;
}
```

This is **Java reflection** for dynamic property access—a technique most Processing users never touch. You built a generic serialization system that auto-saves/loads 60+ parameters. This shows:
- Understanding of metaprogramming
- DRY (Don't Repeat Yourself) principle
- Forward thinking about extensibility

### 2. Observer Pattern Implementation

```java
// Config.pde:149-163
void syncControllers() {
    Table table = this.getFieldsAsTable(FIELDS);
    this.getFieldsAsTable(SETUP_FIELDS, table);
    this.fieldsChanged(table);
}
```

You implemented a proper observer/listener pattern for syncing TouchOSC <-> Config state. This is MVC architecture thinking.

### 3. Object Pooling for Performance

```java
// ParticleManager.pde:27-33
int particleCount = config.MAX_particleMaxCount;
particles = new Particle[particleCount];
for (int i=0; i < particleCount; i++) {
    particles[i] = new Particle(this, config);
}
```

Pre-allocating 30,000 particles and recycling them shows awareness of garbage collection performance issues—a common trap in creative coding that you avoided.

### 4. Wildcard Field Expansion

```java
// MolecularConfig.pde:24-29
String[] _FIELDS = { "show*", "fade*", "flowfield*", "noise*", "particle*", ... };

// Config.pde:843-855
String[] expandFieldList(String[] fields) { ... }
```

Building a glob-style field matcher is clever engineering—you can add new parameters just by naming them correctly.

### 5. Algorithm Understanding

Your optical flow implementation (`OpticalFlow.pde:120-143`) shows you grasped the mathematical foundation:

```java
// Lucas-Kanade style regression for optical flow
xx += fx[i]*fx[i];
xy += fx[i]*fy[i];
// ... least squares computation
a = xx*yy - xy*xy + config.flowfieldRegularization;
```

---

## Novice Patterns (Weaknesses)

### 1. Global Variable Dependency ("g" Prefix Soup)

```java
// JugglingMolecules.pde - 10+ globals
OscP5 gOscMaster;
MolecularConfig gConfig;
MolecularController gController;
Kinecter gKinecter;
int[] gRawDepth;
int[] gNormalizedDepth;
```

**Problem**: Everything accesses `gConfig`, `gController`, etc. directly. The `Controller.pde:26` even reaches into globals:

```java
return gConfig.valueForController(fieldName, this.minValue, this.maxValue);
```

**Impact**: Classes aren't self-contained; testing/reuse is impossible.

### 2. "Magic Numbers" and Hardcoded Values

```java
// Events.pde:41, 47
gConfig.kinectMinDepth = constrain(gConfig.kinectMinDepth + 10, 0, ...);
gConfig.kinectMinDepth = constrain(gConfig.kinectMinDepth - 10, 0, ...);

// MolecularController.pde:124-130
switch (value) {
    case 1: _width = 1280; _height = 960; break;
    case 2: _width = 1024; _height = 768; break;
    // ...
}
```

**Problem**: `10`, screen sizes, row/column counts are hardcoded throughout.

### 3. Copy-Paste Code Smell

```java
// Config.pde - This pattern repeats 5+ times for each type:
void setInt(String fieldName, String stringValue) { ... }
void setInt(Field field, int newValue) { ... }
void setInt(String fieldName, int newValue) { ... }
void setInt(String fieldName, String stringValue, Table changeLog) { ... }
void setInt(Field field, String stringValue, Table changeLog) { ... }
void setInt(Field field, int newValue, Table changeLog) { ... }
```

**Problem**: 1300+ lines in `Config.pde` from repetition. Could be ~400 lines with generics/templating.

### 4. Inconsistent Naming Conventions

```java
// Mixed styles:
int particleId = 0;          // camelCase
int _currentparticleImage;   // underscore prefix + lowercase compound
float _hue;                  // underscore for local
String[] _SETUP_FIELDS;      // underscore + SCREAMING_CASE
PImage _particleImage;       // underscore for "private" field

// Same concept, different names:
particle.clr       // abbreviated
config.fadeColor   // full word
```

### 5. Empty Methods and Dead Code

```java
// Config.pde:209-210
void echo(Table table) {
//TODO...
}

// OpticalFlow.pde:81
void init() {}

// Particle.pde:120
//EXTRA CODE HERE
```

### 6. Exception Swallowing

```java
// Controller.pde:67-68
try {
    // ... update config
} catch (Exception e) {}  // Silent failure!

// Config.pde:345
catch (Exception e) {/* eat this error */}
```

**Problem**: Errors disappear silently, making debugging hard.

### 7. Duplicate Key Bug

```java
// Events.pde:109-116
else if (key == '7') {
    gConfig.blendMode = EXCLUSION;
}
else if (key == '7') {  // <-- Same key! MULTIPLY is unreachable
    gConfig.blendMode = MULTIPLY;
}
```

---

## Patterns Needing Improvement

### 1. Separation of Concerns

`MolecularController.pde` handles:
- OSC message parsing
- File loading/saving logic
- Screen resolution changes
- Image index management
- Color mode toggling

Should be split into: `OSCParser`, `PresetManager`, `DisplaySettings`.

### 2. The "Stringly Typed" Anti-Pattern

```java
// Field names as strings throughout:
gConfig.setFromController("particleGenerateSpread", value, ...);
gConfig.setInt("particleImage", value);
```

Typos won't be caught until runtime. Consider enums or constants.

### 3. Missing Encapsulation

```java
// Particle.pde:134 - Direct access to manager's internal field:
desired = manager.flowfield.lookup(flowFieldLocation);
```

Particles shouldn't know about flowfield implementation.

---

## Narrative from the Comments: A Story of Iterative Art-Tech Evolution

Reading your comments reveals a fascinating project history:

### Act 1: The Festival Dream (2013)

From README.md:

> *"A responsive flow-field of illuminated particles designed for the Calistoga Springs' festival Luminescent Playground held Sept 20-23, 2013"*

> *"The original design also called for an iPad interface to control the remaining 50 variables not intended for public consumption."*

You dreamed big: an interactive art installation with a physical interface (OmiCron), dancers, a SpiroLight creature, and particles responding to movement. The scope was ambitious.

### Act 2: Scope Reduction & Pragmatism

> *"The OmiCron controls were scrapped, and we ended up designing the iPad controls for public use."*

Reality hit. The OmiCron hardware interface was abandoned. Comments reveal the pivot:

```java
// Config.pde:106-108
// MOW: NOTE - no need to save defaults, just pull them from the config variables directly
//	gConfig.saveDefaults();
```

"MOW" (Owen Williams?) leaving notes about simplification decisions.

### Act 3: Technical Debt Acknowledged

Throughout the code, TODO markers show awareness of unfinished work:

```java
// Config.pde:820
//TODO: how to genericise this to current class?

// MolecularConfig.pde:129
//TODO: make this a "setup" factor? and have a control

// Particle.pde:135
desired.x *= -1;	// TODO??? WHAT'S THIS?
```

The `// TODO??? WHAT'S THIS?` is honest—you wrote code that worked but didn't fully understand *why*. This is common in creative coding: tweak until it looks right.

### Act 4: Dreams Deferred (SpiroLight)

The README contains extensive SpiroLight documentation—an autonomous creature that would:

> *"acts as if it were aware of the dancers... path follows along the edge of dancer's body with one of its arms"*

> *"investigating AND keeping its distance... constantly investigating"*

This feature was **never built**. The `experiments/centerPiece_SpiroLight/` folder exists but the main app has no SpiroLight. The dream persisted in documentation while practical constraints won.

### Act 5: The Joy of Discovery

Comments reveal moments of artistic breakthrough:

```java
// Particle.pde:78
int g = (int) map(_y, 0, width, 0, 255);  // NOTE: this is nice w/ Y plotted to width

// Particle.pde:84-85
// NOTE: brightness of .7 so we get jewel tones rather than neon
clr = colorFromHue(nextHue, 1, .7);
```

"This is nice" and "jewel tones rather than neon"—these are artist notes, not programmer notes. You discovered aesthetic effects through experimentation and documented the *feeling*, not just the function.

### Epilogue: The Wisdom of Credits

```java
// OpticalFlow.pde:11-16
/**
 * Note from Trent Brooks NoiseInk project:
 * 	MODIFICATIONS TO HIDETOSHI'S OPTICAL FLOW
 * 	modified to use kinect camera image & optimised a fair bit...
 */
```

Honest attribution shows respect for the community. You built on others' work and acknowledged it—a sign of someone embedded in the creative coding culture.

---

## Summary Profile

| Aspect | Assessment |
|--------|------------|
| **Strengths** | Architectural thinking, performance awareness, algorithm adaptation, reflection/metaprogramming, artistic vision |
| **Weaknesses** | Global coupling, code duplication, inconsistent conventions, incomplete error handling, dead code |
| **Style** | Artist-programmer hybrid; pragmatic "make it work" approach; comments as journal entries |
| **Trajectory** | Self-taught developer who outgrew Processing's typical scope; ready for software engineering principles but prioritizes artistic output |

Your code tells the story of someone who built a working, performant, real-world installation under time pressure—and learned sophisticated techniques along the way while leaving some rough edges. The architecture ambition often exceeded the implementation polish, but the system *worked* for dancers at a festival, which is ultimately what mattered.

---

*Code review generated: 2026-02-06*
