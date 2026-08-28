[![Build and Run Tests](https://github.com/Algebraic-Programming/TaskR/actions/workflows/master.yml/badge.svg)](https://github.com/Algebraic-Programming/TaskR/actions/workflows/master.yml)

```
___________              __   __________ 
\__    ___/____    _____|  | _\______   \
  |    |  \__  \  /  ___/  |/ /|       _/
  |    |   / __ \_\___ \|    < |    |   \
  |____|  (____  /____  >__|_ \|____|_  /
               \/     \/     \/       \/ 
```

TaskR is a lightweight dependency-driven tasking runtime system based entirely on function calls to the [HiCR API](https://github.com/Algebraic-Programming/HiCR)

## Instrumentation (TraCR)

TaskR can trace its runtime behavior (task execution, polling, worker suspension) with [TraCR](https://github.com/Algebraic-Programming/TraCR):

```bash
meson setup build -DbuildInstrumentation=true ...
```

An instrumented run writes a `tracr/` folder into the working directory. Convert it with the `tracr_process` tool (built alongside TaskR) into the format of your choice:

```bash
# Perfetto (open in https://ui.perfetto.dev), Paraver, or a terminal dump
./build/extern/tracr/postprocessing/tracr_process tracr/ perfetto
```

Each worker appears as its own named track with `executing` (annotated with the task id), `polling`, `suspended`, `resumed` and `finished` states.

Note: tracing requires workers pinned to their own OS thread, i.e. the `pthreads` processing unit backend. With other backends (e.g. nOS-V), instrumentation automatically stays off.

## License

Copyright 2025 Huawei Technologies Co., Ltd.

  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
