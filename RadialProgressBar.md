# RadialProgressBar
![RadialProgressBar Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarDemo200.gif)

***

### Contents:
* [Few examples of use](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#few-examples-of-use)
* [BarWidth](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#barwidth-bindable-property)
* [StartAngle](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#startangle-bindable-property)
* [SweepAngle](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#sweepangle-bindable-property)
* [Colors](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#colors-bindable-properties)

***

## Few examples of use:
![Android Demo 1](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarDemo1Android.gif)
![iOS Demo 1](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarDemo1iOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:RadialProgressBar
   SweepAngle="270"
   StartAngle="45"
   PercentageValue="{Binding PercentageValue}"
   BarWidth="80"
   StartColor="Yellow"
   EndColor="Red"
   StartBackgroundColor="White"
   EndBackgroundColor="Black"
   WidthRequest="350"
   HeightRequest="{Binding Source={RelativeSource Self}, Path=WidthRequest}"
   HorizontalOptions="Center"
   VerticalOptions="Center"
   Margin="10" />
```
</p>
</details>

![Android Demo 2](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarDemo2Android.gif)
![iOS Demo 2](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarDemo2iOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:RadialProgressBar
   SweepAngle="360"
   StartAngle="0"
   PercentageValue="{Binding PercentageValue}"
   BarWidth="80"
   StartColor="Yellow"
   EndColor="Red"
   StartBackgroundColor="White"
   EndBackgroundColor="Black"
   WidthRequest="350"
   HeightRequest="{Binding Source={RelativeSource Self}, Path=WidthRequest}"
   HorizontalOptions="Center"
   VerticalOptions="Center"
   Margin="10" />
```
</p>
</details>

***

You can see some of the _RadialProgressBar's properties_ with gifs and a small part of the code below.

### BarWidth Bindable Property 

Progress bar width (you can create a circle or donut with this bindable property). Expected `float` value.

```c#
var progressBar = new RadialProgressBar
{
   BarWidth = 50,
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   BarWidth="80"
   ... />
```

![Adnroid BarWidth](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarBarWidthAndroid.gif)
![iOS BarWidth](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarBarWidthiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:RadialProgressBar
   SweepAngle="360"
   StartAngle="0"
   PercentageValue="{Binding PercentageValue}"
   BarWidth="175"
   StartColor="Yellow"
   EndColor="Red"
   StartBackgroundColor="White"
   EndBackgroundColor="Black"
   WidthRequest="350"
   HeightRequest="{Binding Source={RelativeSource Self}, Path=WidthRequest}"
   HorizontalOptions="Center"
   VerticalOptions="Center"
   Margin="10" />
```
</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#contents)

***

### StartAngle Bindable Property

Starting angle (in degrees) where the progress bar begins. Expected `float` value.

```c#
var progressBar = new RadialProgressBar
{
   StartAngle = 45,
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   StartAngle="{Binding StartAngle}"
   ... />
```

![Adnroid StartAngle](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarStartAngleAndroid.gif)
![iOS StartAngle](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarStartAngleiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:RadialProgressBar
   SweepAngle="{Binding SweepAngle}"
   StartAngle="{Binding StartAngle}"
   PercentageValue="{Binding PercentageValue}"
   BarWidth="{Binding BarWidth}"
   StartColor="#E7FD8C"
   EndColor="#91C035"
   StartBackgroundColor="#FB0003"
   EndBackgroundColor="#1D00FB"
   WidthRequest="350"
   HeightRequest="{Binding Source={RelativeSource Self}, Path=WidthRequest}"
   HorizontalOptions="Center"
   VerticalOptions="Center"
   Margin="10" />
```
</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#contents)

***

### SweepAngle Bindable Property

Sweep angle (in degrees) measured clockwise. Expected `float` value.

```c#
var progressBar = new RadialProgressBar
{
   SweepAngle = 270,
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   SweepAngle="{Binding SweepAngle}"
   ... />
```

![Android SweepAnglex](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarSweepAngleAndroid.gif)
![iOS SweepAngle](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarSweepAngleiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:RadialProgressBar
   SweepAngle="{Binding SweepAngle}"
   StartAngle="{Binding StartAngle}"
   PercentageValue="{Binding PercentageValue}"
   BarWidth="{Binding BarWidth}"
   StartColor="#E7FD8C"
   EndColor="#91C035"
   StartBackgroundColor="#FB0003"
   EndBackgroundColor="#1D00FB"
   WidthRequest="350"
   HeightRequest="{Binding Source={RelativeSource Self}, Path=WidthRequest}"
   HorizontalOptions="Center"
   VerticalOptions="Center"
   Margin="10" />
```
</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#contents)

***

### Colors Bindable Properties

Gradient colors for progress and background. If you don't want to use a gradient, just set the "start" and "end" colors to the same value. Expected `Xamarin.Forms.Color`.

```c#
var progressBar = new RadialProgressBar
{
   StartColor = Color.Yellow,
   EndColor = Color.Red,
   StartBackgroundColor="#FB0003",
   EndBackgroundColor="#1D00FB",
   ...
};
```
or
```xaml
<progressBars:RadialProgressBar
   StartColor="Yellow"
   EndColor="Red"
   StartBackgroundColor="#FB0003"
   EndBackgroundColor="#1D00FB"
   ... />
```

![Android Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarProgressColorsAndroid.gif)
![iOS Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/RadialProgressBar/RadialProgressBarProgressColorsiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:RadialProgressBar
   SweepAngle="{Binding SweepAngle}"
   StartAngle="{Binding StartAngle}"
   PercentageValue="{Binding PercentageValue}"
   BarWidth="{Binding BarWidth}"
   StartColor="#E7FD8C"
   EndColor="#91C035"
   StartBackgroundColor="#FB0003"
   EndBackgroundColor="#1D00FB"
   WidthRequest="350"
   HeightRequest="{Binding Source={RelativeSource Self}, Path=WidthRequest}"
   HorizontalOptions="Center"
   VerticalOptions="Center"
   Margin="10" />
```
</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/RadialProgressBar#contents)

***
