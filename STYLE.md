### Import fonts
```
$font-family-otf: "FVHCircularXX";
$font-family-ttf: "Roboto_Mono";
$font-style: "Regular",
"Bold",
"Light",
"Medium",
"SemiBold",
"Book",
"Italic",
"MediumItalic";

// ttf
@each $font in $font-family-otf {
    @each $style in $font-style {
        @font-face {
            font-family: #{$font}-#{$style};
            src: url(/assets/fonts/#{$font}/#{$font}-#{$style}.otf) format("TrueType");
            }
        }
}

// otf
@each $font in $font-family-ttf {
    @each $style in $font-style {
        @font-face {
        font-family: #{$font}-#{$style};
        src: url(/assets/fonts/#{$font}/#{$font}-#{$style}.ttf) format("TrueType");
        }
    }
}

```

### Animation
### rotate-spin
```
.roll {
    animation: rotate-spin 2s linear infinite;
    -webkit-animation: rotate-spin 2s infinite;
}
@keyframes rotate-spin {
    0% {
    -webkit-transform: rotate(0deg);
    }
    100% {
    -webkit-transform: rotate(360deg);
    }
}
```
### flicker
``` 
.flicker {
    animation: flicker-animation 1s linear infinite;
    -webkit-animation: flicker-animation 1s linear infinite;
}
@keyframes flicker-animation {
    0% {
        opacity: 1;
    }
    50% {
        opacity: 0.3;
    }
    100% {
        opacity: 1;
    }
}

```