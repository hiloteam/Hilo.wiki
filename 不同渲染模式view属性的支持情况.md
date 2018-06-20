不同渲染模式view属性的支持情况

| feature\renderType |                  Canvas                 |    DOM    | WebGL |   Flash   |
|--------------------|-----------------------------------------|-----------|-------|-----------|
| image              | yes                                     | yes       | yes   | yes       |
| x,y                | yes                                     | yes       | yes   | yes       |
| rotation           | yes                                     | yes       | yes   | yes       |
| scaleX,scaleY      | yes                                     | yes       | yes   | yes       |
| alpha              | yes                                     | yes       | yes   | yes       |
| visible            | yes                                     | yes       | yes   | yes       |
| mask               | yes                                     | yes       | no    | no        |
| align              | yes                                     | no        | yes    | no        |
| clipChildren       | no                                      | yes       | no    | no        |
| blendMode          | yes                                     | no        | no    | no        |
| background         | CSS颜色值,canvas的gradient或pattern填充 | CSS颜色值 | no    | CSS颜色值 |

