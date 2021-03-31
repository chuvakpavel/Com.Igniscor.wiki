# DetailedProgressBar
![DetailedProgressBar Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/Demo/ProgressBarDemo200.gif)

***

### Contents:
* [Few examples of use](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#few-examples-of-use)
* [Orientation](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#orientation-bindable-property)
* [BorderWidth](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#borderwidth-bindable-property)
* [BorderColor](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#bordercolor-bindable-property)
* [OuterCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#outercornerradius-bindable-property)
* [InnerCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#innercornerradius-bindable-property)
* [ProgressTextOrientation](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#progresstextorientation-bindable-property)
* [ProgressTextPosition](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#progresstextposition-bindable-property)
* [FontSize](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#fontsize-bindable-property)
* [FontName](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#fontname-bindable-property)
* [StringFormat](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#stringformat-bindable-property)
* [Colors](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#colors-bindable-properties)

***

## Few examples of use:
![Android Horizontal Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarDemoAndroid.gif)
![iOS Horizontal Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarDemoiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />
```

</p>
</details>

![Android Vertical Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarDemoAndroid.gif)
![iOS Vertical Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarDemoiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

***

You can see some of the _DetailedProgressBar's properties_ with gifs and a small part of the code below.

### Orientation Bindable Property

Progress bar orientation (Horizontal/Vertical). Default value is _Horizontal_.

```c#
var progressBar = new DetailedProgressBar
{
   Orientation = ProgressBarOrientation.Horizontal,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   ... />
```

![Android Horizontal Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarDemoAndroid.gif)
![iOS Horizontal Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarDemoiOS.gif)
![Android Vertical Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarDemoAndroid.gif)
![iOS Vertical Demo](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarDemoiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### BorderWidth Bindable Property 

Progress bar border width. Expected `float` value.

```c#
var progressBar = new DetailedProgressBar
{
   BarWidth = 50,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   BarWidth="50"
   ... />
```

![Android Horizontal BorderWidth](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarBorderWidthAndroid.gif)
![iOS Horizontal BorderWidth](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarBorderWidthiOS.gif)
![Android Vertical BorderWidth](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarBorderWidthAndroid.gif)
![iOS Vertical BorderWidth](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarBorderWidthiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### BorderColor Bindable Property 

Progress bar border color. Expected `Xamarin.Forms.Color` value.

```c#
var progressBar = new DetailedProgressBar
{
   BorderColor = Color.Red,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   BorderColor="#3878C5"
   ... />
```

![Android Horizontal BorderColor](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarBorderColorAndroid.gif)
![iOS Horizontal BorderColor](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarBorderColoriOS.gif)
![Android Vertical BorderColor](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarBorderColorAndroid.gif)
![iOS Vertical BorderColor](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarBorderColoriOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### OuterCornerRadius Bindable Property 

Progress bar corner radius. Expected `float` value.

```c#
var progressBar = new DetailedProgressBar
{
   OuterCornerRadius = 15f,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   OuterCornerRadius="20"
   ... />
```

![Adnroid Horizontal OuterCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarOuterCornerRadiusAndroid.gif)
![iOS Horizontal OuterCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarOuterCornerRadiusiOS.gif)
![Adnroid Vertical OuterCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarOuterCornerRadiusAndroid.gif)
![iOS Vertical OuterCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarOuterCornerRadiusiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### InnerCornerRadius Bindable Property 

Progress bar progress corner radius. Expected `float` value.

```c#
var progressBar = new DetailedProgressBar
{
   InnerCornerRadius = 15f,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   InnerCornerRadius="20"
   ... />
```

![Adnroid Horizontal InnerCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarInnerCornerRadiusAndroid.gif)
![iOS Horizontal InnerCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarInnerCornerRadiusiOS.gif)
![Adnroid Vertical InnerCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarInnerCornerRadiusAndroid.gif)
![iOS Vertical InnerCornerRadius](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarInnerCornerRadiusiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### ProgressTextOrientation Bindable Property

Progress bar text orientation (Start/Center/End). Default value is `Start`.

```c#
var progressBar = new DetailedProgressBar
{
   ProgressTextOrientation = ProgressBarTextOrientation.Center,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   ProgressBarTextOrientation="End"
   ... />
```

<details>
<summary>ProgressTextOrientation.Start</summary>
<p>

![Adnroid Horizontal ProgressTextOrientation.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextOrientationStartAndroid.gif)
![iOS Horizontal ProgressTextOrientation.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextOrientationStartiOS.gif)
![Adnroid Vertical ProgressTextOrientation.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextOrientationStartAndroid.gif)
![iOS Vertical ProgressTextOrientation.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextOrientationStartiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Start"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Start"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

<details>
<summary>ProgressTextOrientation.Center</summary>
<p>

![Adnroid Horizontal ProgressTextOrientation.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextOrientationCenterAndroid.gif)
![iOS Horizontal ProgressTextOrientation.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextOrientationCenteriOS.gif)
![Adnroid Vertical ProgressTextOrientation.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextOrientationCenterAndroid.gif)
![iOS Vertical ProgressTextOrientation.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextOrientationCenteriOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

<details>
<summary>ProgressTextOrientation.End</summary>
<p>

![Adnroid Horizontal ProgressTextOrientation.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextOrientationEndAndroid.gif)
![iOS Horizontal ProgressTextOrientation.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextOrientationEndiOS.gif)
![Adnroid Vertical ProgressTextOrientation.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextOrientationEndAndroid.gif)
![iOS Vertical ProgressTextOrientation.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextOrientationEndiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="End"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="End"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### ProgressTextPosition Bindable Property 

Progress bar text position (Start/Center/End/Relative/Attached). Default value is `Attached`.

```c#
var progressBar = new DetailedProgressBar
{
   ProgressTextPosition = ProgressBarTextPosition.Center,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   ProgressTextPosition="Relative"
   ... />
```

<details>
<summary>ProgressTextPosition.Start</summary>
<p>

![Adnroid Horizontal ProgressTextPosition.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionStartAndroid.gif)
![iOS Horizontal ProgressTextPosition.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionStartiOS.gif)
![Adnroid Vertical ProgressTextPosition.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionStartAndroid.gif)
![iOS Vertical ProgressTextPosition.Start](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionStartiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Start"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Start"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

<details>
<summary>ProgressTextPosition.Center</summary>
<p>

![Adnroid Horizontal ProgressTextPosition.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionCenterAndroid.gif)
![iOS Horizontal ProgressTextPosition.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionCenteriOS.gif)
![Adnroid Vertical ProgressTextPosition.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionCenterAndroid.gif)
![iOS Vertical ProgressTextPosition.Center](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionCenteriOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Center"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Center"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

<details>
<summary>ProgressTextPosition.End</summary>
<p>

![Adnroid Horizontal ProgressTextPosition.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionEndAndroid.gif)
![iOS Horizontal ProgressTextPosition.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionEndiOS.gif)
![Adnroid Vertical ProgressTextPosition.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionEndAndroid.gif)
![iOS Vertical ProgressTextPosition.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionEndiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="End"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="End"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

<details>
<summary>ProgressTextPosition.Attached</summary>
<p>

![Adnroid Horizontal ProgressTextPosition.Attached](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionAttachedAndroid.gif)
![iOS Horizontal ProgressTextPosition.Attached](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionAttachediOS.gif)
![Adnroid Vertical ProgressTextPosition.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionAttachedAndroid.gif)
![iOS Vertical ProgressTextPosition.End](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionAttachediOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

<details>
<summary>ProgressTextPosition.Relative</summary>
<p>

![Adnroid Horizontal ProgressTextPosition.Relative](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionRelativeAndroid.gif)
![iOS Horizontal ProgressTextPosition.Relative](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextPositionRelativeiOS.gif)
![Adnroid Vertical ProgressTextPosition.Relative](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionRelativeAndroid.gif)
![iOS Vertical ProgressTextPosition.Relative](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextPositionRelativeiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Relative"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Relative"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### FontSize Bindable Property

Progress bar font size. Expected `float` value.

```c#
var progressBar = new DetailedProgressBar
{
   FontSize = 12f,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   FontSize="15"
   ... />
```

![Android Horizontal FontSize](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarFontSizeAndroid.gif)
![iOS Horizontal FontSize](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarFontSizeiOS.gif)
![Android Vertical FontSize](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarFontSizeAndroid.gif)
![iOS Vertical FontSize](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarFontSizeiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="Black"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### FontName Bindable Property

Progress bar font name. Expected `string` value.

```c#
var progressBar = new DetailedProgressBar
{
   FontName = "SansitaSwashed-Regular.ttf",
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   FontName="SansitaSwashed-Regular.ttf"
   ... />
```

![Android Horizontal FontName](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarFontNameAndroid.gif)
![iOS Horizontal FontName](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarFontNameiOS.gif)
![Android Vertical FontName](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarFontNameAndroid.gif)
![iOS Vertical FontName](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarFontNameiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### StringFormat Bindable Property

Progress bar text StringFormat. Expected `string` value. Default value is `"{0:0%}"`

```c#
var progressBar = new DetailedProgressBar
{
   StringFormat = "{0}°C",
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   StringFormat="{}{0}°C"
   ... />
```

![Adnroid Horizontal Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextColorsAndroid.gif)
![iOS Horizontal Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextColorsiOS.gif)
![Adnroid Vertical Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextColorsAndroid.gif)
![iOS Vertical Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextColorsiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   StringFormat="{}{0:0}%"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   StringFormat="{}{0:0}%"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***

### Colors Bindable Properties 

Gradient colors for text, progress, background. If you don't want to use a gradient, just set the "start"("primary") and "end"("secondary") colors to the same value. Expected `Xamarin.Forms.Color`.

```c#
var progressBar = new DetailedProgressBar
{
   StartBackgroundColor = Color.DarkOliveGreen,
   EndBackgroundColor = Color.Red,
   StartProgressColor = Color.Yellow,
   EndProgressColor = Color.Black,
   PrimaryTextColor = Color.Black,
   SecondaryTextColor = Color.White,
   ...
};
```
or
```xaml
<progressBars:DetailedProgressBar
   StartBackgroundColor="DarkOliveGreen"
   EndBackgroundColor="Red"
   StartProgressColor="Color.Yellow"
   EndProgressColor="Color.Black"
   PrimaryTextColor="Color.Black"
   SecondaryTextColor="Color.White"
   ... />
```

![Adnroid Horizontal Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextColorsAndroid.gif)
![iOS Horizontal Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/HorizontalProgressBar/HorizontalProgressBarTextColorsiOS.gif)
![Adnroid Vertical Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextColorsAndroid.gif)
![iOS Vertical Colors](https://github.com/chuvakpavel/Com.Igniscor/blob/main/WikiFiles/VerticalProgressBar/VerticalProgressBarTextColorsiOS.gif)

<details>
<summary>See code</summary>
<p>

```xaml
<!-- Horizontal Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Horizontal"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   HeightRequest="100"
   VerticalOptions="Center" />

<!-- Vertical Progress Bar-->
<progressBars:DetailedProgressBar
   Orientation="Vertical"
   PercentageValue="{Binding PercentageValue}"
   OuterCornerRadius="{Binding OuterCornerRadius}"
   InnerCornerRadius="{Binding InnerCornerRadius}"
   FontSize="{Binding FontSize}"
   BorderWidth="{Binding BorderWidth}"
   BorderColor="{Binding BorderColor}"
   FontName="SansitaSwashed-Regular.ttf"
   ProgressTextPosition="Attached"
   ProgressTextOrientation="Center"
   PrimaryTextColor="Black"
   SecondaryTextColor="White"
   StartProgressColor="#E7FD8C"
   EndProgressColor="#91C035"
   StartBackgroundColor="#1D00FB"
   EndBackgroundColor="#FB0003"
   WidthRequest="100"
   HorizontalOptions="Center" />
```

</p>
</details>

[Go to Contents](https://github.com/chuvakpavel/Com.Igniscor/wiki/DetailedProgressBar#contents)

***