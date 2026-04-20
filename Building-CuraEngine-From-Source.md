## System Requirements

### Windows
- Python 3.12 or higher
- Ninja 1.10 or higher
- VS2022 or higher
- CMake 3.23 or higher
- nmake
- Conan >=2.7.0 <3.0.0

### MacOs
- Python 3.12 or higher
- Ninja 1.10 or higher
- apply clang 11 or higher
- CMake 3.23 or higher
- make
- Conan >=2.7.0 <3.0.0

### Linux
- Python 3.12 or higher
- Ninja 1.10 or higher
- gcc 13 or higher
- CMake 3.23 or higher
- make
- Conan >=2.7.0 <3.0.0

## Installation
We are using conan to manage our dependencies and build configuration. If you have never used [Conan](https://conan.io/) read their [documentation](https://docs.conan.io/2/) which is quite extensive and well maintained. 

#### Notes on builds for Windows
For some people, following these steps in powershell alone don't work all the way. We advice you to either follow the 'Visual Studio' hints in this writeup (probably better if you want to work within that program anyway), or, if you want to use the command-line only (MSVC compiler as standalone, basically), first start 'x64 Native Tools Command Prompt for VS<year>', then start a (sub) powershell in that, _then_ follow the instructions.

### 1. Configure Conan

Before you start, if you use conan for other (big) projects as well, it's a good idea to either switch conan-home and/or backup your existing conan configuration(s).

That said, installing our config goes as follows:

```bash
pip install conan==2.7.1
conan config install https://github.com/ultimaker/conan-config.git
conan profile detect --force
```

### 2. Clone CuraEngine
```bash
git clone https://github.com/Ultimaker/CuraEngine.git
cd CuraEngine
```

### 3. Install & Build CuraEngine (Release OR Debug)

#### Release
```bash
conan install . --build=missing --update
```

Skip these next two lines when on Windows, if you want to work in Visual Studio (as opposed to from the command line):
```bash
cmake --preset conan-release
cmake --build --preset conan-release
```

#### Debug

```bash
conan install . --build=missing --update -s build_type=Debug
```

Skip these next two lines when on Windows, if you want to work in Visual Studio (as opposed to from the command line):
```bash
cmake --preset conan-debug
cmake --build --preset conan-debug
```

#### Visual Studio

For working within Visual Studio, on Windows: Perform the debug and/or release steps as above, skipping the appropriate steps.
Then, open the CuraEngine folder in VisualStudio. Select 'Build All' from the build menu (possibly after selecting whether you want to build the debug or release configuration, in the interface).

### 4. Activate Conan Run Environment

```bash
# For Linux/MacOS
source build/[Debug,Release]/generators/conanrun.sh
```

```powershell
# For Windows (Powershell)
.\build\[Debug,Release]\generators\conanrun.bat
```

### 5. Connecting to Cura 
If you run cura_app.py with the option --external-backend, Cura will wait for an external backend when hitting the slice button.

You can slice using your development environment by running the following command. 

```bash
./build/[Debug,Release]/CuraEngine connect 127.0.0.1:49674
```

If a slice fails you will need to increment the port number the next time you run this command. 

### Troubleshooting

Some error messages and their potential causes:

* `[Could not find a package configuration file provided by "rapidjson" (requested version 1.1.0)](https://www.google.com/search?q=Could+not+find+a+package+configuration+file+provided+by+%22rapidjson%22+%28requested+version+1.1.0%29+with+any+of+the+following+names)` &ndash; this error has been encountered when trying to build a version prior to 5.2. Try again on version 5.2 or later.
* `Make Error: Could not read presets from : Unrecognized "version" field` &ndash; Make sure that you're using CMake 3.23 or later (the version bundled with Ubuntu 22.04 is not new enough).
* Errors contacting jfrog.artifactory.com or similar &ndash; make sure you've run `conan remote remove cura`.

# Running CuraEngine
## From Cura

You can run CuraEngine using a frontend, such as Cura. You can find intructions for this on the [Cura wiki](https://github.com/Ultimaker/Cura/wiki/Getting-Started).

## From Command Line
To run CuraEngine from the command line you need a settings JSON file, which can be found in the Ultimaker/Cura repository.

Run `CuraEngine help` for a general description of how to use the CuraEngine tool.
