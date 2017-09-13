
# Install Java

Open Windows PowerShell and type:

    > java -version

If the message is similar to this one:

    java version "1.8.0_144"
    Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
    Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)

Go to the next step. If Java is not installed, abort this testing!

# Get latest release

Go to:

    https://github.com/masmangan/friendly-computing-machine/releases

and download the latest release.

# Run 

    java -cp sum-<RELEASE NUMBER>-SNAPSHOT.jar s2b.tst.sum.App

# Test Cases

## Test Case 001

| Action | Expected|
| ------------- | ------------- |
| Type '0' in field A | |
| Type '0' in field B| A= 0,000000 B= 0,000000 SUM= 0,000000 |


## Test Case 002

| Action | Expected|
| ------------- | ------------- |
| Type '1' in field A | |
| Type '0' in field B| A= 0,000000 B= 0,000000 SUM= 1,000000 |


## Test Case 003

| Action | Expected|
| ------------- | ------------- |
| Type '0,5' in field A | |
| Type '0,5' in field B| A= 0,500000 B= 0,500000 SUM= 1,000000 |


## Test Case 004

| Action | Expected|
| ------------- | ------------- |
| Type '-10' in field A | |
| Type '0' in field B| ERRO |


## Test Case 005

| Action | Expected|
| ------------- | ------------- |
| Type '0' in field A | |
| Type '-10' in field B| ERRO |

