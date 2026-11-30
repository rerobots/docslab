# Examples of docslab in mdBook


```cpp docslab
// hardshare: heliumdev/cubecell-draw-demo
// command: source .platformio/penv/bin/activate && cd m/Heltec-CubeCell-Board/examples/cubecell-helium-us915-basic && pio run -t upload && pio device monitor
// destpath: m/Heltec-CubeCell-Board/examples/cubecell-helium-us915-basic/src/main.cpp
// repoUrl: https://github.com/helium/longfi-platformio.git
// ---
#include "Arduino.h"

void setup()
{
    Serial.begin(115200);
}

void loop()
{
    delay(1000);
    Serial.println("Hola, mundo!");
}
```

For a layout with tabs, instead of the default stacked components, use
`layout: tabs` in the prelude; for example,

```py docslab
# hardshare: test/test
# runEnv: py
# layout: tabs
# ---
print("hola")
```


## References

* [Source code of this example](https://github.com/rerobots/docslab/tree/main/examples/mdbook)
* [Live deployment](https://docslab.org/examples/mdbook/)
