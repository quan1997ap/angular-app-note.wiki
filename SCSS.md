demo https://jsonformatter.org/scss-to-css
# 1. map-get
```
$colors: (
  blue: #007dc6,
  blue-hover: #3da1e0
);
a {
   color: map-get($colors, blue);
}

```

# 2. map-get
```
$colors: (
  primary: #BE0062,
  secondary: #D3A108
);

$custom-colors: (
  primary: #20B7CE
);

$allcolors: map-merge($colors, $custom-colors);


.color-test {
  padding: 1em;
  background: map-get($allcolors, primary);
}
```