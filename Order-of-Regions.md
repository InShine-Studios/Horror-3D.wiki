Region is supposed to group codes with similar category and region can minimize code blocks that is contained in that specific region to improve code readability and navigation. Region name must be `CamelCase`.

This are the order of the regions in the project:
1. Enums: self explanatory
2. Events: `event Action` fields declaration
3. Constants: `static field`s and `const`s
4. Variables: both public and private mutable variables, can be divided if too many vars are used
5. SetGet: setter and getter functions for variable
6. MonoBehaviour: All functions that is mentioned [here](https://docs.unity3d.com/Manual/ExecutionOrder.html). Most used MonoBehaviour functions are `Awake()`, `Start()`, `OnEnable()`, and `OnDisable()`
7. Additional stuff: mostly for function that is specifically programmed for a class