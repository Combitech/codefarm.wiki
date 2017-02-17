A CI flow in Code Farm is represented by a number of steps. Each step is associated with a baseline specification and is triggered to run when a new baseline is generated from the associated baseline specification. A baseline consists of collected references to type instances. The step may contain a job represented by a custom script.

The *baseline specification* specifies what to collect before generating a baseline using the following parameters:
* **collectType** Which type to collect
* **criteria** A boolean expression using [boolean-parser](https://www.npmjs.com/package/boolean-parser) matching tags on type instances.
* **limit** How many type instances to collect
* **latest** TODO

For example a *baseline specification* with a *criteria* equal to `"step:CG:success AND !step:Test:fail"` will match type instances of type *collectType* that have tag `step:CG:success` but misses tag `step:Test:fail`.

When a *step* is finished all type instances included in the baseline content that triggered the step is taged with a tag of the format `step:STEP_NAME:STEP_STATUS` (e.g. `step:CG:success`, `step:Test:fail`, ...)

![CI Flow Class Diagram](http://yuml.me/28c53aab)

### Example
The following simplified *baseline specifications* and *steps* represents the flow below

![Example CI Flow](http://yuml.me/diagram/scruffy/class/[Revision]-->[Gate], [Gate]-->[Test], [Gate]-->[Build])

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
