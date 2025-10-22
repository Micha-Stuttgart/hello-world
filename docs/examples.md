# Examples and Usage

This section demonstrates common tasks and customizations.

## Replace the Octocat image
```html
<img src="https://octodex.github.com/images/spidertocat.png" id="octocat" alt="Spider Octocat" />
```

## Introduce yourself
```html
<p>Hello World! I’m [username]. This is my website!</p>
```

## Use a local image from `images/`
```html
<img src="./images/create-octocat.png" id="octocat" alt="My custom Octocat" />
```

## Adjust styles inline or via a new stylesheet
```html
<style>
#octocat { width: 300px; margin: 20px auto; }
p { font: 24px Monaco, monospace; width: 600px; }
</style>
```

## Add another centered image with a class
```html
<style>
.centered-image { display: block; margin: 50px auto; width: 200px; }
</style>
<img src="https://placekitten.com/400/400" class="centered-image" alt="A cute kitten" />
```
