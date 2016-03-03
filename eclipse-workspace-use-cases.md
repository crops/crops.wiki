## eclipse-crops

### Eclipse workspace use cases

We should not impose a proscribed workspace onto the user, rather they should be able to choose their own and even have multiple workspaces. We are limited on Mac and Windows by the exposed directory provided by the VM, which we map to "/crops/<platform>" inside the containers.

#### Simple (App Developer) Use Cases

1. Each application (project) contains its own zephyr source tree.
```
/crops
  /<platform>
    /<workspace_1>
      /<project_1>
        Makefile
        prj.conf
        /src
          main.c
          Makefile
        /zephyr-project
          ...
      /<project_2>
        ...
        /zephyr-project
    /<workspace_2>
      ...
```  
2. All applications (projects) use shared common zephyr source
```
/crops
  /<platform>
    /<workspace_1>
      /zephyr-project  <- actual source tree
      /<project_1>
        Makefile
        prj.conf
        /src
          main.c
          Makefile
        /zephyr-project <- linked folder
          ...
      /<project_2>
        ...
        /zephyr-project <- linked folder
    /<workspace_2>
      /zephyr-project_2 <- another instance of source tree
        ...
      /<project_2_1>
        ...
```  
3. All workspaces share common zephyr source tree
```
/crops
  /<platform>
    /zephyr-project  <- actual source tree
    /<workspace_1>
      /<project_1>
        Makefile
        prj.conf
        /src
          main.c
          Makefile
        /zephyr-project <- linked folder
          ...
      /<project_2>
        ...
        /zephyr-project <- linked folder
    /<workspace_2>
      /<project_2_1>
        /zephyr-project <- linked folder
        ...
```

#### ##Advanced (Zephyr OS Developer) Use Cases##
1. Each workspace contains its own zephyr project
```
/crops
  /<platform>
    /<workspace_1>
      /zephyr-project  <-- Eclipse project (shared lib project)
      /<project_1>
        Makefile
        prj.conf
        /src
          driver.c
          Makefile
      /<project_2>
    /<workspace_2>
      /zephyr-project-2 <-- Another version of zephyr source
      ...
```
2. Another use case not envisioned yet