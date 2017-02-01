Welcome to the codefarm wiki!

# Debug
## segfault
Enable coredumps in linux (per shell)
```
ulimit -c unlimited
```
When something crashes in that shell a `core` file is created.

### Using GDB
```
gdb /usr/bin/nodejs core
```
The node binary is stripped and contains no debug info which means that debugging the coredump using this method doesn't give much unless the crash is within a debug-built module. If that is suspected, build that module using debug.

### Using LLDB
#### Installing lldb
```
sudo apt-get install lldb lldb-3.8-dev
```
#### Install llnode for package
```
npm install llnode
```
#### Start debugging
Generate memory maps
```
node_modules/llnode/scripts/readelf2segments.py core > core.ranges
export LLNODE_RANGESFILE=core.ranges
```

Start lldb with core dump
```
lldb -c core
```
Load llnode plugin
```
(lldb) plugin load node_modules/llnode/out/Release/obj.target/llnode.so
```
lldb llnode commands:
* `v8 bt` - Javascript backtrace
