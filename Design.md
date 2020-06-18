# Design

## Style guidlines

### Fonts

![Fonts](images/fonts.PNG)

| Element | Font              | Size   |
| ------- | ----------------- | ------ |
| h1      | Open-Sans Bold    | 30pt   |
| h2      | Open-Sans Bold    | 22.5pt |
| p       | Open-Sans regular | 12pt   |
| Button  | Open-Sans Bold    | 14.4pt |

### Colors

![colors](images/colors_styleguide.PNG)

| Name   | Colorcode |
| ------ | --------- |
| Purple | #832EAD   |
| Blue   | #505EAC   |
| Cyan   | #4398B3   |
| White  | #FFFFFF   |
| Black  | #000000   |

### Buttons

#### Review buttons

![buttons](images/buttons.PNG)

#### Regular form button

![Regular buttons](images/form_button.PNG)

#### Radio buttons

Selected radiobuttons turn white with the standard purple as textcolor and inset dropshadow/border. \
Non-selected radiobuttons stay purple with white text. \
![Radio buttons](images/radio_buttons.PNG)

#### Gradient

- The gradient container has a broder radius of 0.6rem

![gradient](images/gradient.PNG) \
`linear-gradient(` \
`138deg,` \
`#832ead 0%,` \
`#4398b5 100%` \
`)`

### Blurred dating background

To make the app more appealing and romantic looking we used stock images of dating scenarios for the background. We put a blur filter over the images so the user does not get completely distracted by the image, it is only there to give a romantic feel to the website.

![background](images/background.PNG)

## Page layout

- The text is always white and displayed on gradient a box.
- The text inside of the gradient container is always 1em away from the left side.

![liken layout](images/liken_layout.PNG)

<!-- Insert Style guide -->

#login .container {
background: var(--purple-blue-gradient);
max-width: 24rem;
margin: 0 1rem;
padding: 1rem;
border-radius: 0.6rem;
}
