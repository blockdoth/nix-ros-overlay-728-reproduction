## A reproduction of the issue mentioned here
https://github.com/blockdoth/nix-ros-overlay-728-reproduction

## How to reproduce

Run the following command
```bash
nix eval .#rosbridge-library.propagatedBuildInputs
```
You will get the following result

```nix
[ «derivation /nix/store/kcfz1rrs2jn2v05jx5qsijs5sz5h2afm-python3.13-bson-0.5.10.drv» «derivation /nix/store/fs5spcf0lwcj7m6yrrbsmfpvh1a1d5cy-python3.13-pillow-11.3.0.drv» «derivation /nix/store/0idgahif0dx7dyjamm3bb179ki6ppkvd-ros-jazzy-rclpy-7.1.5-r1.drv» «derivation /nix/store/pxi88dlzm9yv1fqm5zgbcqifzkffvcz7-ros-jazzy-rosidl-default-runtime-1.6.0-r3.drv» ]
```
Observe that it contains the derivation`...python3.13-bson-0.5.10.drv` which should be `pymongo`