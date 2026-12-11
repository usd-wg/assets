# References Tests

## Overriding Internal References From A Different LayerStack
A common pattern observed from DCCs is to use internal references to represent components or subcomponents while allowing them to keep exports down to one USD layer. Using internal references reduces file size and it is often paired with native instancing for performance benefits as well. Here is an example of what an export of a component model may look like with subcomponents that are internally referenced:

_ComponentWithInternalReferences.usda_ 
```python
#usda 1.0
(
    ...
)

def Xform "World" (
    kind = "component"
)
{
    class Scope "Prefabs"
    {
        def Xform "bolt" (
            kind = "subcomponent"
        )
        {
            ...

            def Mesh "bolt" ( ... ) { ... }
            def Scope "Looks"
            {
                def Material "copper" { ... }
            }
        }

        ...
    }

    def Scope "Geometry"
    {
        def "bolt_01" (prepend references = </World/Prefabs/bolt>) { ... }
        def "bolt_02" (prepend references = </World/Prefabs/bolt>) { ... }
        ...
    }
}
```
This pattern works as intended, but has led to some confusion for end users based on how the internal references behave within the LayerStack they are created or other LayerStacks. The examples below illustrate these differences in behavior.

### Overriding an Internal Reference Target in the Same LayerStack
When you edit or override an internal reference target within the same LayerStack where the internal reference is created, all prims referencing the target will update instantaneously. This produces an interesting "linked" editing experience of multiple assets on the Stage.

You can run this code in `usdview` to simulate that "linked" editing experience. Load `./OverridingReferencedInternalReferencesTest/ComponentWithInternalReferences.usda` on the stage in `usdview` and then run this in the interpreter window:
```python
stage = usdviewApi.stage
# Changing the color of the material in the prototype affects all internal references.
prim = stage.GetPrimAtPath("/World/Prefabs/bolt/Looks/copper/Shader")
color = prim.GetAttribute("inputs:diffuseColor")
color.Set((1.0, 0.0, 0.0))
```
You'll see that the code is editing the `inputs:diffuseColor` of the internal reference target, but all of the prims at reference `</World/Prefabs/bolt>` are updated. The resolved value of the bolt "copies" change to `(1, 0 ,0)`.
![](./screenshots/InternalReferenceOvrInLayerStack.gif)

### Overriding an Internal Reference Target from a Different LayerStack
When you create an external reference of the asset containing the internal references (e.g. a component model referenced into an assembly model), you can no longer author direct opinions on the target of the internal reference. That target is only accessible in the previous LayerStack.

Here is an example of an assembly model that references the previous component model. In this new LayerStack, we seemingly have access to the "Prefabs" prim hierarchy, but that is not the same namespace that was used for the internal references. If you attempt to change the color of the bolt prefab expecting it to broadcast the change to all the prims that reference it like in the previous LayerStack, you'll notice the behavior is different here.

_OverridingReferenceInternalReferencesTest.usda_ 
```python
#usda 1.0
(
    ...
)

def Xform "World" (
    kind = "assembly"
)
{
    def "ComponentWithInternalReferences_01" (
        prepend references = @./OverridingReferencedInternalReferencesTest/ComponentWithInternalReferences.usda@
    )
    {
        over "Prefabs"
        {
            over "bolt"
            {
                over "Looks"
                {
                    over "copper"
                    {
                        over "Shader"
                        {
                            color3f inputs:diffuseColor = (1, 0, 0) (
                                hidden = false
                                renderType = "color"
                            )
                        }
                    }
                }
            }
        }
    }
}
```
When you load `./OverridingReferencedInternalReferencesTest.usda` on the stage, you can see that the override is applied and correctly resolved on the prefab.
![](screenshots/external_reference_prefab_override.png)
But the repetitions of that bolt, show that their resolved value has not changed.
![](screenshots/external_reference_copy_unaffected.png)

## Xform Ops on the Referenced Prim
An asset's defaultPrim should not author xformOps: when a scene places the referenced asset with `UsdGeomXformable::AddXformOp()`, the new op is appended after the asset's own ops in `xformOpOrder`, and is applied inside the asset's transform instead of on top of it.

Both assets in `./XformOpsOnDefaultPrim/` are a post modeled lying along +X and stood upright with `xformOp:rotateZ = 90`. They differ only in where that op is authored:

| Asset | `rotateZ` authored on |
| --- | --- |
| `PostWithXformOpsOnDefaultPrim.usda` | the defaultPrim `/Post` |
| `PostWithXformOpsOnChild.usda` | the child `/Post/geo` |

`./XformOpsOnDefaultPrimTest.usda` references each asset and places it with `AddTranslateOp()`. The authored `xformOpOrder` on each referencing prim is exactly what `AddTranslateOp()` writes:

| Prim | Asset | Composed `xformOpOrder` | Requested position | Resulting position |
| --- | --- | --- | --- | --- |
| `/World/BadPost` | `PostWithXformOpsOnDefaultPrim.usda` | `["xformOp:rotateZ", "xformOp:translate"]` | `(10, 0, 0)` | `(0, 10, 0)` |
| `/World/GoodPost` | `PostWithXformOpsOnChild.usda` | `["xformOp:translate"]` | `(-10, 0, 0)` | `(-10, 0, 0)` |

When you load `./XformOpsOnDefaultPrimTest.usda`, the green post stands on its intended position, while the red post floats above the origin (marked by usdview's axes) instead of standing on the yellow marker.

| Color | Prim |
| --- | --- |
| Green | `/World/GoodPost`, referencing `PostWithXformOpsOnChild.usda` |
| White | `/World/goodPostIntendedPlacement`, where `GoodPost` is placed |
| Red | `/World/BadPost`, referencing `PostWithXformOpsOnDefaultPrim.usda` |
| Yellow | `/World/badPostIntendedPlacement`, where `BadPost` is placed |

![](screenshots/xformops_on_defaultprim_addxformop.png)

## License

These assets are provided under the [Apache 2.0](../../LICENSE) license.
