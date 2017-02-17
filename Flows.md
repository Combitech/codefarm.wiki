The *baseline specification* specifies what to collect before generating a baseline using the following parameters:
* **collectType** Which type to collect
* **criteria** A boolean expression using [boolean-parser](https://www.npmjs.com/package/boolean-parser) matching tags on type instances.
* **limit** How many type instances to collect
* **latest** TODO

For example a *baseline specification* with a *criteria* equal to `"step:CG:success AND !step:Test:fail"` will match type instances of type *collectType* that have tag `step:CG:success` but misses tag `step:Test:fail`.

When a *step* is finished all type instances included in the baseline content that triggered the step is taged with a tag of the format `step:STEP_NAME:STEP_STATUS` (e.g. `step:CG:success`, `step:Test:fail`, ...)

![CI Flow Class Diagram](https://g.gravizo.com/source/cd_flow_a?https%3A%2F%2Fraw.githubusercontent.com%2FCombitech%2Fcodefarm%2Fmaster%2FREADME.md)
<!---
cd_flow_a
@startuml
hide empty methods
hide empty fields
hide circle
class Step <<Type>> {
  name : String
  criteria : String
  script : String
  tagScript : String
}
class Flow <<Type>>
class Baseline <<Type>> {
  name : String
  content : Array
}
class Specification <<Type>>
class Collector <<Array>> {
  name : String
  collectType : String
  criteria : String
  limit : Number
  latest : Boolean
}

Step ..> Specification : baseline
Step ..> Flow : flow
Baseline .right. Specification
Specification \*-down- Collector : collectors

@enduml
cd_flow_a
--->

### Example
The following simplified *baseline specifications* and *steps* represents the flow below
![Example CI Flow](https://g.gravizo.com/source/g_ci_flow_ex_a?https%3A%2F%2Fraw.githubusercontent.com%2FCombitech%2Fcodefarm%2Fmaster%2FREADME.md)

```js
specifications = [ {
  _id: "Gate",
  collectors: [ {
    name: "commits",
    collectType: "coderepo.revision",
    criteria: "!step:Gate:success",
    limit: 1,
    latest: false
  } ]
}, {
  _id: "Test",
  collectors: [ {
    name: "commits",
    collectType: "coderepo.revision",
    criteria: "step:Gate:success",
    limit: 1,
    latest: false
  } ]
}, {
  _id: "Build",
  collectors: [ {
    name: "commits",
    collectType: "coderepo.revision",
    criteria: "step:Gate:success",
    limit: 1,
    latest: false
  } ]
} ]

steps = [ {
  name: "Gate",
  baseline: { id: "Gate" },
}, {
  name: "Test",
  baseline: { id: "Test" },
}, {
  name: "Build",
  baseline: { id: "Build" },
} ]
  
```
