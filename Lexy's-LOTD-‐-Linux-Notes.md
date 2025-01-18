This document serves as a sort of guide but also notes for getting a complicated modding list for Skyrim, installed, patched, and playing.

# Initial Installation

* Install Skyrim SE from Steam on Linux the traditional way
* Use rocketbacon install script to install MO2 and configure Steam

### Enable font smoothing:
1. Open `protontricks`
1. Select your prefix
1. Select "Change a setting"
1. Find the `fontsmooth=rgb` option
1. Click OK

# Guide Start

## Pre-Install Instructions

We need some dotnet SDKs and additional runtimes that are listed in the guide, we'll download these installers and install them into our wine prefix. Since we're using Proton through Steam, we'll use `protontricks` to tinker our prefix. Open Proton Tricks, select Skyrim, then select "Run an arbitrary executable" option, find our `dotnet-sdk-8.0.404-win-x64.exe` and `VC_redist.x64.exe` and install them.

