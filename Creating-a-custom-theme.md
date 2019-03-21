Stretto uses Bootstrap. When creating a theme, you will need the bulk of Bootstrap's CSS or else Stretto will not display properly.

## Recommended way to go about creating a theme

### 1. Create a LESS file

Create it in [`static/less/`](https://github.com/ohnx/stretto/tree/71cdade380d039dd0858c002f0cbf6c7f091b5d6/static/less).

### 2. Use this base:

```less
/* -=-=-=-=[ bootstrap/bootswatch ]=-=-=-=-*/
@import "bootstrap/less/bootstrap.less";
@import "bootswatch/cerulean/variables.less";
@import "bootswatch/cerulean/bootswatch.less";

/* -=-=-=-=[ bootstrap slider ]=-=-=-=-*/
@import "bootstrap-slider/src/less/rules.less";
@import "bootstrap-slider/src/less/variables.less";

/* -=-=-=-=[ stretto-specific stuff ]=-=-=-=-*/
@import "theme_base.less";
```

### 3. Modify variables and stuff

See bootswatch's `variables.less` file to know exactly what you can change.

### 4. Add it to Stretto

Modify the [`Gruntfile.js`](https://github.com/ohnx/stretto/blob/71cdade380d039dd0858c002f0cbf6c7f091b5d6/Gruntfile.js#L3) to include your custom theme filename (without the `.less` extension) in the array.

Also, modify [`config.js`](https://github.com/ohnx/stretto/blob/71cdade380d039dd0858c002f0cbf6c7f091b5d6/config.defaults.js#L17) to include your custom theme filename (without the `.less` extension) in the array.

e.g. if my filename were `pink.less`, I would add `'pink'` in the arrays.

### 5. Restart Stretto

Restart the Stretto app

### 6. Select your theme

Under the Settings menu, there is a select option for the theme. Click on that and select your theme!

## Troubleshooting

Check `static/css/themes/` to see if there are any files named after your theme there. If not, grunt is not picking up on your theme. Check to make sure that step 4 was executed correctly and there are no typos.