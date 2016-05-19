This page details the sandbox API; that is, the API used for the parent and child processes to communicate. For the reference PHP parent, please check the PHP API page.

## Creating the child process
The parent process is responsible for executing the `sandbox` binary as a child process. It should pass along two additional open file descriptors (3 and 4), which are used by the sandbox to communicate with the parent. The sandbox program will send RPCs to the parent on fd 4 and look for their response on fd 3. In addition to these file descriptors, the parent will pass a number of command line arguments to the sandbox, these are `path_to_python memory_limit_bytes cpu_limit_secs [preload_dir]`.

The `path_to_python` argument should be the string path to the python executable, *according to the child*. This path does not need to actually exist on the filesystem, and it is the parent's responsibility to somehow make this file path actually lead to a real python executable. Note that python itself bases its own paths around this path, so if you specify /usr/bin/python, then python will be looking for its libraries in either /usr/lib64 if python is 64-bit or /usr/lib if python is 32-bit (so in other words, it looks in ../lib64 or ../lib). The parent should ensure that these directories lead to python's libraries so that it initializes properly.

The `memory_limit_bytes` and `cpu_limit_secs` are used to curtail the resource usage of the sandbox. A value of 0 can be specified to use default values, which are 200MiB of memory and 5 seconds of CPU time. Note that the memory limit is on the address space of the sandbox, not on the size of the resident set, so making it too low is not recommended as python may have difficulty loading up its builtin modules, especially when `preload_dir` is also set.

The `preload_dir` argument is optional. If specified, it should point to a *real* path on the filesystem containing .so files to preload before starting up the sandbox. If specified, this will cause the sandbox to load up certain .so files before initializing the sandbox, as it cannot link in those files after initialization is complete. This argument should generally point at the lib-dynload directory inside of python's lib directory. If this is not specified, the parent process must make a pure-python implementation of the json library available or else the sandbox will not function.

Example: `./sandbox /usr/bin/python 0 0 /usr/lib64/python3.5/lib-dynload`

In addition to passing along fds 3 and 4 and specifying the command line arguments, the parent must also specify a small handful of environment variables:
* PYTHONPATH must include the directory of the sandbox's `lib` directory; in the reference PHP implementation this is /usr/lib/sandbox. These directories should be according to what the sandbox sees, they do not need to actually exist on the filesystem.
* LD_PRELOAD must be the *real* location of `libsbpreload.so`, which is generally in the same directory as the `sandbox` binary.
* It is recommended to define PYTHONDONTWRITEBYTECODE to prevent python from attempting to write .pyc files (if your filesystem abstraction is read-only), and PYTHONNOUSERSITE to prevent python from adding the current user's site-packages directory to PYTHONPATH.

## RPC format
After the sandbox has been started, it will start communicating to the parent process via fds 3 and 4 as described above. The sandbox is incapable of receiving unsolicited messages from the parent, and every message it sends must have exactly one reply. The format generally uses JSON, however during initialization some non-JSON messages must be passed from the parent to the child. Each RPC message forms a single line and is terminated by the newline character ("\n"). The maximum line length for responses is 65535 bytes, including the terminating newline. There is no defined maximum line length for requests, the parent should choose some sane cutoff and also be prepared to receive maliciously-constructed requests that are larger than that cutoff.

### Requests
The RPC request from the child to the parent is always a JSON document and contains the following keys:
* ns (int): The namespace of the request. System calls use namespace 0, internal sandbox calls use namespace 1, and namespace 2 and beyond are reserved for application-specific uses. The application may also opt to use other data such as strings instead of ints for this field, however any messages sent by the sandbox itself will use ints.
* name (string): The string name of the method to call. Internal sandbox RPCs will only ever use lowercase alphanumeric characters and underscores for this field, however application code is free to use whatever.
* args (list): This is a list of arguments to call the method with; a list will always be sent even if there are no arguments (in that case it will be an empty list). The arguments themselves can be any arbitrary data, it is up to the application to make sense of them. For internal calls, consult the documentation below for what the arguments are for any given call.

The request may additionally contain the following keys:
* raw (bool): If true, the response is expected to be a space-separated list of data rather than a JSON object. This key is specified during initialization of the JSON library on the sandbox, so failing to honor this parameter will result in the sandbox failing as it is unable to parse a JSON reply at this point. See the Raw Response section for more details on the formatting. If this key is not specified, it should be treated as if it were false. Only the namespace 0 system calls `open`, `stat`, `read`, and `close` have defined raw semantics; the parent may treat any other call asking for raw responses as malicious and terminate the sandbox as the sandbox is not equipped to handle raw responses for any calls other than those 4 specified above, or it may return a regular JSON response even though raw was specified.

Examples:
```json
{"ns": 0, "name": "open", "args": ["/usr/lib64/python3.5/site.py", 524288]}
{"ns": 0, "name": "read", "args": [5, 8], "raw": true}
```
The examples above are spaced out for readability, however the sandbox will generate the most compact representation possible (e.g. without spaces). Depending on the version of json-c the sandbox was compiled with, forward slashes may or may not be escaped. The parent is expected to be able to handle both escaped and unescaped forward slashes (any parser that conforms to the JSON specification should do this).

### Response
The RPC response from the parent to the child is generally a JSON document unless the child specified the "raw" key in the request and that key is boolean true. In that event, please see the Raw Response section. The remainder of this section assumes we are sending a regular (not raw) response.

The response document must contain the following keys:
* code (int): Success indicator or error code. For system calls (namespace 0), a negative code generally indicates an error whereas a positive code or 0 indicates success (depending on the syscall). For all other codes, 0 indicates success and any other value indicates error -- a positive value being which type of python exception to raise and a negative value indicating a fatal error that should abort the sandbox with the given exit code. Please see the Raising Exceptions section for information on what number corresponds to what python exception.

The response document may contain the following keys:
* errno (int): An error number to set as the errno variable for system calls (namespace 0) or when instructed to raise an OSError (all other namespaces). If instructed to raise an OSError, this key is required.
* data (any): The response data for the RPC. This field is optional for some system calls (namespace 0) and required for all other calls. If code indicates an error, this field should contain a descriptive error message as a string. Some system calls require this field as well, and the documentation for them describes what format the data should take.
* base64 (bool): If specified and has a value of true, this indicates that data is a base-64 encoded string. The data key is required and must be a string if this is specified and true. If not specified, a value of false should be assumed. The child will handle decoding the data before passing it off to any user code.

Examples:
```json
{"code": -1, "errno": 2, "data": "No such file or directory"}
{"code": 0, "data": {"custom": ["data", "goes", "here"]}}
{"code": 20, "data": "MTIzNDU2Nzg5MDEyMzQ1Njc4OTA=", "base64": true}
```

### Raw Response
A raw response still occupies a single line and is terminated with a newline character. However, it uses a simple space-separated format instead of a JSON document, namely `code errno data`. The code and errno parameters have the same semantics as for regular responses, and the exact format of data is described in the below sections detailing individual calls. Only the namespace 0 system calls `open`, `stat`, `read`, and `close` have defined raw semantics; the parent may treat any other call asking for raw responses as malicious and terminate the sandbox as the sandbox is not equipped to handle raw responses for any calls other than those 4 specified above, or it may return a regular JSON response even though raw was specified.

Examples:
```
0 0 5 1033 8630 1 0 0 265 0 1463166355 1463166355 1463166355 4096 0
4 0 AuW8yg==
```

### Raising Exceptions
The parent can specify that a python exception be raised by specifying a positive number as the `code` in the response. Unless otherwise specified, the `data` parameter must be a string containing an error message. Not every exception may be defined depending on the version of python, and some exceptions may have different semantics. Check the python documentation for more information.

Code | Exception
----:|-----------
   1 | ImportError<sup>1</sup>
   2 | IndexError
   3 | KeyError
   4 | MemoryError
   5 | NotImplementedError
   6 | OSError<sup>2</sup>
   7 | OverflowError
   8 | RuntimeError
   9 | StopIteration
  10 | StopAsyncIteration
  11 | SyntaxError<sup>3</sup>
  12 | TypeError
  13 | ValueError
  14 | ZeroDivisionError

<sup>1</sup> The `data` key may either be a string or an object with a `name`, `path`, and `message` key (whose values are strings)

<sup>2</sup> The `errno` key must be defined. The `data` key may either be a string or an object with a `strerror`, `filename`, and `filename2` keys (filename2 and strerror are optional in this case, all values are strings).

<sup>3</sup> The `data` key must be an object with the `filename`, `lineno`, `offset`, `text`, and `message` keys (all of which exception lineno and offset are strings; lineno and offset being ints).

The application can define additional exceptions to be raised by extending the sandbox.EXCEPTION_MAP dict. It is recommended that custom exceptions begin numbering at 100 or later to leave room for future expansion of official exceptions.

## Calls
This section documents all system calls and internal sandbox calls that a parent process must implement. System calls use namespace 0 whereas internal sandbox calls use namespace 1.

### System calls
Coming soon

### Sandbox calls
Coming soon