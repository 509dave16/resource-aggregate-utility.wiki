# Notes
- Person is the only resource type that is adjacent aggregated
- Place is NOT suppose to be aggregated, BUT we are going to be implement the function with a filter specification to allow for different types to be specified such that we don’t shoot ourselves in the foot when we submit the project. And we will make clear what we thought and how it can be rectified with the filter option in the usage of the example.
- Type and Order are the keys to the kingdom. Name is almost irrelevant as it does not have an impact on the business rules. It’s simply used as a part of deriving the aggregate data. That’s it.
- This is meant to be a testable and flexible function. We will write test(s) for it.
- Input:
```javascript
const resources = [{
        type: 'Person',
        order: 1,
        name: 'Brian',
      }, {
        type: 'Place',
        order: 2,
        name: 'Ohio',
      }, {
        type: 'Place',
        order: 12,
        name: 'Ohio',
      }, {
        type: 'Person',
        order: 14,
        name: 'Sarah',
`      },  {
        type: 'Person',
        order: 199,
        name: 'Sam',
      }, {
        type: 'Person',
        order: 19,
        name: 'Eric',
      }, {
        type: 'Place',
        order: 20,
        name: 'Home',
      }
    ];
```
- Output:
```javascript
[
  {
    "type": "Person",
    "order": 1,
    "people": [
      "Brian"
    ]
  },
  {
    "type": "Place",
    "order": 2,
    "name": "Ohio"
  },
  {
    "type": "Place",
    "order": 12,
    "name": "Ohio"
  },
  {
    "type": "Person",
    "order": 19,
    "people": [
      "Sarah",
      "Eric"
    ]
  },
  {
    "type": "Place",
    "order": 20,
    "name": "Home"
  },
  {
    "type": "Person",
    "order": 199,
    "people": [
      "Sam"
    ]
  }
]
```
# Approach Tasks(numbers indicate pomodoro units)
- [X] 2 : Think of and write up approach tasks, function specs, and function unit tests for the design
- [X] 1 : Create GitHub project
- [X] 2 : Transfer all relevant design information from other sources to the Github projects wiki, etc...
- [X] 4(P.S. took way to long re-using parts of another repo) : Setup project skeleton/scaffolding with todos and empty code file shells
- [X] 2 : Write unit tests for the business logic, use challenge I/O
- [X] 6 : Get the business logic working first, which should not be UI dependent. Once all the tests pass.
- [X] 4 : Refactor Aggregate Adjacent Resource Function to accept a static Class after the resources parameters. This will make things hopefully a little more clear and re-usable.
- [X] 1 : Migrate I/O data to it's own folder to be usable by both test and examples for that matter
- [ ] 2: Write simple UI to consume the business logic
- [ ] Polish UI to make it more appealing and usable(aka actionable)
- [ ] Work on getting it deployed to firebase

# Utility Function(s) Specs(NOTE: this rough draft needs to be re-written)
- **Aggregate Adjacent Resources** : 0-n resources must be grouped in place based on the order and their common type(if that type is requested to be aggregated)
  1. Order the resource collection ASC/DESC based on the specified `order` attribute(s)
  2. Iterate over the resource collection doing the following:
     1. Keep track of the previously visited resource(aka **PVR**)
     2. Keep track of the the max resource order(aka **MRO**)
     3. Use the **PVR** to determine if the currently visited resource(aka **CVR**) should be in the current resource group(aka **CRG**).
        - `type` attribute(s) must be looked up in the filter specification(aka **FS**) that was passed into the function as a parameter. IF the type attribute spec(aka **TAS**) is in the **FS**, then if the **CRG** is `undefined` we go ahead and define a new **CRG**. ELSE rollup the **CVR** into the defined **CRG**. Also need to update the **MRO**.
     4. If the **TAS** exists but differs from the **CRG**, then we need to reset the **CRG** to be the **CVR**. Also need to put the **MRO** on the **CRG** before it's reset in addition to the **CRG** being pushed onto the result collection(aka **RC**)
  3. At the end of iteration, the **CRG** needs to be pushed onto the **RC**.
  4. Return the **RC**

# Utility Function(s) Unit Tests(or cases)
- **Aggregate Adjacent Resources**
  - Interface `aggregateAdjacentResources(resources, derivedAttrs, ?orderAttrSpec, ?typeAttrSpec)
  1. Test that some `Person` resources are grouped
  2. Test that some `Person` resources are not grouped based on the natural ordering
  3. Test that `Place` resources are not grouped at all
  4. `TODO: Added more cases that are felt to be relevant as the implementation proceeds`