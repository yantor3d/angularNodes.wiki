# angularNodes
Utility nodes for performing calculates on doubleAngle values.

## Description
Maya math nodes mostly use double for their input and output values. This requires the creation of unitConversion nodes when manipulating values that connect to or from an angular attribute like rotate. The sheer volume of unitConversion nodes that can be present in a rig can bloat the node graph and slow down the rig. The nodes in this plugin use angular values as their input and output attributes, so no unitConversion nodes will be created when building node networks that drive or are driven by doubleAngle attributes.

## Plugin Contents
### Nodes
- [angleBinaryOp](https://github.com/yantor3d/angularNodes/wiki/Angle-Binary-Operator)
- [angleMultiOp](https://github.com/yantor3d/angularNodes/wiki/Angle-Multi-Operator)
- [angleScalarOp](https://github.com/yantor3d/angularNodes/wiki/Angle-Scalar-Operator)
- [angleUnaryOp](https://github.com/yantor3d/angularNodes/wiki/Angle-Unary-Operator)
- [clampAngle](https://github.com/yantor3d/angularNodes/wiki/Clamp-Angle)