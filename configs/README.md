# Configuration files

I use `launch.example.json` with `launch.cmd --config`. Copy it to a private location and replace the three path placeholders. Use forward slashes in Windows JSON paths or escape each backslash. Relative model paths start at the config's directory. Use `""` for the drafter to turn drafting off. The launcher accepts only the documented scalar settings. Set `lan` to `true` only on a trusted network.

I keep the remaining JSON files as native engine references. They use an executable, DLL directory, environment and argument list. Replace all angle-bracket placeholders before using them with a native runner. The automatic profile lists common settings only. The launcher selects additional settings from the GPU architecture. The three RTX 3060 profiles show the default, all-SSD Engram and 512K variants. Actual available memory determines capacity.
