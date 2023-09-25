You can specify compilation options under the `CSSCompilerOptions` parameter, which:

# Pretty

- `bool Pretty` produces an pretty, formatted and indented output. Example:

```scss
main {
    position: relative;

    div + nav {
        color: red;
    }
}
```

Pretty:

```css
main div + nav {
    color: red;
}

main {
    position: relative;
}
```

Non-pretty:

```css
main div+nav{color:red}main{position:relative}
```

# UseVarShortcut

- `bool UseVarShortcut` specifies if the compiler should rewrite `--variable` to `var(--variable)` in the value context, example:

```css
:root {
    --red: #FF1100;
}

div {
    color: --red;
}
```

Will be rewrited to:

```css
div {
    color: var(--red);
}
```

And it will NOT rewrite if the variable is inside an string:

```scss
div {
    color: --red;
    background: url('--red');
}

// becomes:
div {
    color: var(--red);
    background: url('--red');
}
```