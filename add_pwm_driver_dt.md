# NUC980添加PWM驱动

NUC980自带两个PWM控制器，每个PWM控制器有四路独立的PWM输出。PWM对于控制LED、直流电机、电磁阀等设备时还是挺有作用的。coonix中用到了PWM0中的PWM00，PWM01和PWM02三个通道。

## 内核设置

首先进入 menuconfig

```
make linux-menuconfig
```

然后选择

* Device Drivers → Pulse-Width Modulation (PWM) Support
* Device Drivers → Pulse-Width Modulation (PWM) Support → NUC980 PWM0 support

如果选择用到了PWM1，也可以将 *NUC980 PWM1 support* 选上。output pin 可以先选 No output。具体的PWM输出管脚可以在设备树中配置。

然后保存即可

## 设备树配置

### 配置引脚
nuc980.dsti中pwm00默认配置的引脚是PG0，但是板子上连接的是PD12,所以需要给pwm00新增一组pinctrl。在nuc980-coonix.dts文件中的apb中添加如下内容：

```
		pinctrl: pinctrl@b0000000 {
			pwm00 {
				pinctrl_pwm00_PD: pwm00-PD {
					nuvoton,pins =
						<3 0xC 0x6 0>;
				};
			};
		};
```

pwm00表明这组pinctrl属于外设pwm00, pinctrl_pwm00_PD是这个pinctrl节点的label，后面可以通过这个label引用这个节点。

```
nuvoton,pins =
    <3 0xC 0x6 0>;
```
nuc980用一个长度为4的数组来表示GPIO的功能，第一个元素代表GPIO bank，0对应的是PA，1对应的是PB，3对应的是PD。
第二个代表GPIO编号，0xC也就是12。结合前面的3，这个pin就是PD12。第三个元素代表 Multi-function Pin (MFP) 引脚功能。这个查手册可以知道 ，PD12用于PWM00输出时，应当设置为MFP6，所以第三个元素应该填0x6。
第四个元素保留，暂时没有用到。

### 使能PWM控制器

在nuc980-coonix.dts文件中的apb中添加如下内容即可
```
		pwm00: pwm00@b0058000 {
			compatible = "nuvoton,nuc980-pwm0";
			pinctrl-0 = <&pinctrl_pwm00_PD>;
			status = "okay";
		}
```

在这里通过label *pinctrl_pwm00_PD* 标签引用了前面建立的pinctrl节点。


## 测试

下面通过shell操作sysfs来控制PWM输出。首先进入目录

```
# cd /sys/class/pwm/pwmchip0
# ls
```

可以看到该目录下有这几个文件

```
device     export     npwm       subsystem  uevent     unexport
```

和GPIO类似，PWM也有export和unexport文件，所以操作也是和GPIO一样的。首先向export文件中写入对应的PWM通道编号。PWM00肯定是对应着0了。

```
# echo 0 > export
```

然后发现当前文件夹内多出了 pwm0 文件夹，进入这个文件夹内可以发现有如下文件：

```
duty_cycle  enable      period      polarity    uevent
```

根据文件名称可以知道：
    * duty_cycle: 用于设置PWM占空比，单位为ns，分辨率为us。
    * enable:     用于使能/禁用PWM输出，写入1时使能PWM，写入0时禁用PWM。
    * period:     用于设置PWM周期，单位为ns，分辨率为us。
    * polarity:   用于设置PWM极性，写入normal时正常极性输出，写入inversed反相输出（NUC980不支持此功能）。

例如让PWM00输出一个频率为 20KHz，占空比为 20%的PWM信号应该进行如下操作：

```
# echo 1 > enable
# echo 50000 > period
# echo 12500 > duty_cycle
```

最后，如果对PWM操作结束了可以向 unexport 文件中写入对应的PWM通道号，这样对应的pwmX文件夹就会消失。

```
# echo 0 > unexport
```

pwm0文件夹就消失了。

