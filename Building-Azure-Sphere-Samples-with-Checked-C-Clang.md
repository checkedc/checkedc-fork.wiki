These are instructions to build the Azure Sphere Samples on Linux. Using these instructions you can build the samples either with the default (GCC) compiler or with the Checked C Clang compiler.

Some of the samples have two subdirs:
1. HighLevel apps: These are built for target arm-poky-linux-musleabi
2. Real-time (RT) apps: These are built for the arm-none-eabi baremetal target. They need a baremetal ARM sysroot.

**Setup the Azure Sphere SDK**
Follow the "Install the evaluation SDK" for Linux steps mentioned [here](https://docs.microsoft.com/en-us/azure-sphere/product-overview/2010-retail-evaluation?tabs=linux&pivots=cli) to setup the Azure Sphere SDK.
By default, the SDK is installed at `/opt/azurespheresdk`. We will refer to this location as `SDK_TOP` in this wiki.

**Setup the baremetal ARM toolchain**
```
export ARM_GNU_PATH=<some/path/gcc-arm-none-eabi>
mkdir $ARM_GNU_PATH && cd $ARM_GNU_PATH
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/9-2019q4/gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2?
tar -xvf gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2* -C $ARM_GNU_PATH --strip 1
```

**Clone the Azure Sphere Samples**
```
Navigate to https://dev.azure.com/msazuresphere/4x4/_git/AppSamples
Click on the "Clone" button on the right hand side and click "Generate Git Credentials"
git clone https://msazuresphere@dev.azure.com/msazuresphere/4x4/_git/AppSamples
cd AppSamples
git checkout checkedc
```

**Setup the samples to build with clang**
```
cd AppSamples/LocalSamples
sudo ./setup_samples_for_clang.sh $ARM_GNU_PATH
```
The above script will do the following:
1. It seems that Clang does not know how to invoke a baremetal (arm-none-eabi) linker. So it ends up invoking `ld.lld` which does not exist in a baremetal toolchain. So we need to create a symlink:
`ln -s $ARM_GNU_PATH/bin/arm-none-eabi-ld $ARM_GNU_PATH/bin/ld.lld`

2. We create the following two CMake files which set the correct target flags for Clang:
`$SDK_TOP/CMakeFiles/AzureSphereToolchain_clang.cmake` which is a copy of `$SDK_TOP/CMakeFiles/AzureSphereToolchain.cmake`
`$SDK_TOP/CMakeFiles/AzureSphereRTCoreToolchain_clang.cmake` which is a copy of `$SDK_TOP/CMakeFiles/AzureSphereRTCoreToolchain.cmake`.

**Build the samples with the default (GCC) compiler**
```
cd AppSamples/LocalSamples
./build_samples.sh --sample-path=HelloWorld/HelloWorld_HighLevelApp
```
This will generate the build dir under `HelloWorld/HelloWorld_HighLevelApp/build`.

**Build the samples with the checkedc-clang compiler**
```
export PATH=<path/to/checkedc-clang/bin>:$PATH
cd AppSamples/LocalSamples
./build_samples.sh --sample-path=HelloWorld/HelloWorld_HighLevelApp --build-with-clang
```
This will generate the build dir under `HelloWorld/HelloWorld_HighLevelApp/build_clang`.