## Current Design of Directory Structure

```
Send-Fudes
--> src
--> --> client
        // All client-side code including react components, redux logic, assets like css
--> --> --> test
        // Client-side test
--> --> server 
        // Server-side logic
--> --> --> test
        // Server-side tests
--> node_modules
--> config 
    // Config folder that we can adjust for our application
```