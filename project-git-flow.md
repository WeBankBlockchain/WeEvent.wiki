源代码管理以主干开发，分支维护为原则：
- 开发者通过Fork主仓库来开发featrue特性，然后提交PR。
- 主干master上的代码经过测试验证后，发布新版本。
- 新版本发布过程：
  - 在master（包括代码库和文档库）上打版本tag。
  - 发布readthedocs在线文档。
  - 然后拉一个新分支，用来长期维护这个版本。

详细流程如下图：
![WorkFlow](https://github.com/WeBankFinTech/WeEvent-docs/blob/master/docs/image/workflow.png)