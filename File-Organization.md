# 1. New Micro-Service folder structure

 <br />
  Ex: 

        -src
          -api
            -graph (example)
              -graph-api.ts
              -graph-api.spec.ts
            -api.module.ts
          -controllers
            -main
              -main.controller.ts
              -main.controller.spec.ts
          -features
            -feature-name
              -models
                -feature-name-models.ts (will contain enums, interfaces and types for the same feature)
              -services
                -feature-name.service.ts
                -feature-name.service.spec.ts
              -feature-name-consts.ts
            -feature-name.module.ts
          -models
            -topic-name.models.ts (will contain enums, interfaces and types for the same topic)
            -general.models.ts (for generic types)
          -services
            -generic-service-name (a service that is commonly used by others)
              -generic-service-name.service.ts
              -generic-service-name.service.spec.ts
            -services.module.ts
          -utils (will hold general utils that are commonly used by others)
            -string
              -string-utils.ts
              -string-utils.spec.ts

<br />


What is the difference between a Service and a Util?<br />
A service has external dependencies, often the logic can be more 'complicated'.<br />
A util has no external dependencies and no state, hence the functions in it are 'pure' and 'simple', they take input and return output without relying on anything external.<br />