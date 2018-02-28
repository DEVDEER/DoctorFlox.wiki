DoctorFlox is a lightweight MVVM library for .NET. It is taking a lot of code and ideas from [MVVM Light Toolkit](http://www.mvvmlight.net/) by Laurant Bugnion. We also took ideas and code from [Prism](https://github.com/PrismLibrary/Prism) because they told us that WPF is not in their focus anymore (see this [Issue](https://github.com/PrismLibrary/Prism/issues/1211)).

At the time we started our work on the project it was pretty unclear, where MvvmLight will head to. It had broken dependencies in a lot of projects because the component ServiceLocator was taken over by another team and they decided to change their namespaces internally. For a few months there wasn't a new verison of MvvmLight which now is available. 

This broght up the idea to implement something by ourselves because we although we still like the lightweight approach of MvvmLight we don't think that bundling in one specific IoC container is a good idea. That was the starting point for DoctorFlox.

We polished the source code and got rid of the Silverlight and DotnetFx components. We concentrate on the full .NET Framework currently. Future releases might involve .NET Core components too.

## DoctorFlox?

We are a bunch of Geeks and so Star Trek is kind of a natural source for project names to us. This beeing said we decided to use Dr. Phlox as our inspiration. He is always patient and looks to ordinary humans just like we do some times :-). Anyway! In order to not conflict with some weird search engine issues (you know what we mean) we decided to use a `F` instead of the `Ph`. In fact it doesn't matter in our opinion because package names like `SlowCheetah` worked out very well.

## The Logo

![Logo](https://devdeer.blob.core.windows.net/shared/doctorflox/doctorflox_128.png)

Our good friend [Martin](http://martin-dahms.de) designed the logo for us. We like it a lot because it nicely combines coding and curly braces of WPF binding together with the admirable figure of Phlox's face making his unique bright smile. Thanks Martin!

## Installation

DoctorFlox is available on [NuGet](https://www.nuget.org/packages/devdeer.DoctorFlox). Using NuGet tools just type

    install-package devdeer.DoctorFlox