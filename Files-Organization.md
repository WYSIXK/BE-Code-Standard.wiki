# 1. New Service folder structure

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
          -models
            -topic-name.models.ts (will contain enums, interfaces and types for the same topic)
            -general.models.ts (for generic types)
          -services
            -feature-name
              -feature-name.service.ts
              -feature-name.service.spec.ts
            -services.module.ts
          -utils
            -some-utils.ts
            -some-utils.spec.ts

<br />