1. Install the Dotnet Core 3.1 (or later) SDK
2. Clone the repository
3. Go to the src folder
4. Run "dotnet build"
5. Run "dotnet test" for running the Unit Tests

All test should pass and the software is available under .\RiscVSim\bin\Debug\netcoreapp3.1
Please copy this folder to a folder of your choice (i.e. C:\temp and rename it to patosim and you are done.

6. Copy the OpCodeSamples from .\RiscVSim\OpCodeSamples to your new created folder.
7. Run ".\RiscVSim OpCodeSamples\load_and_store.txt" and the output should be similar like this

    \#\# Configuration

    \# Start : 24.01.2020 17:10:51

    \# CPU : Rv64I

    \# Memory : Dynamic

    \# Debug : Disabled

    \# File : OpCodeSamples\load_and_store.txt

    \#\# Program details:

    \# Initial Program Counter = 100

    \# Address 100

    03 35 00 40 83 35 80 40 33 06 B5 00 23 38 C0 40 83 36 00 41

    \# Address 400

    0A 00 00 00 00 00 00 00 0A 10 00 00 00 00 00 00

    \#\# Simulation stopped : 24.01.2020 17:10:52

    \# Register States

    X00 = 00000000  X01 = 00000000  X02 = 00000000  X03 = 00000000

    X04 = 00000000  X05 = 00000000  X06 = 00000000  X07 = 00000000

    X08 = 00000000  X09 = 00000000 !X10 = 0000000A !X11 = 0000100A

    !X12 = 00001014 !X13 = 00001014  X14 = 00000000  X15 = 00000000

    X16 = 00000000  X17 = 00000000  X18 = 00000000  X19 = 00000000

    X20 = 00000000  X21 = 00000000  X22 = 00000000  X23 = 00000000

    X24 = 00000000  X25 = 00000000  X26 = 00000000  X27 = 00000000

    X28 = 00000000  X29 = 00000000  X30 = 00000000  X31 = 00000000

    X32 = 00000114`
