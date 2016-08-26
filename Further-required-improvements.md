1. Graph improvements: 
 * https://github.com/Mirantis/k8s-AppController/issues/37#issuecomment-242417290
1. Building process improvements (separate image with prepared dependencies, which could be then reused between compilations).
1. Separate image used to in preparation process from resultant image in which sources/golang utils are not needed.