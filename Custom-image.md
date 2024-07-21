1) Install PlaceholderAPI plugin<br>
https://www.spigotmc.org/resources/placeholderapi.6245/<br>
2) Turn your image to base64<br>
https://www.base64-image.de/<br>
3) Create a new yml file in the placeholderAPI expansions file for example custom_image.yml<br>
4) Add this code to custom_image.yml
```
placeholders:
  custom_image:
    type: static
    text: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUA..."
```
<br>
5) Change custom_image to your image name(this will be use as the placeholder)<br>
6) Change the text: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUA..." To your base64 image<br>

# How to use the custom image <br>

8) For this example the name image is custom_image so the placeholder is %custom_image%<br>
9) Add the placeholder to the message<br>
```
world:
  DESERT:
    message: "%custom_image%"
    display: "title"
    sound:
      - ""
    commands:
    - ""
    - ""
    particles:
      type: ""
      count: 10
      offsetX: 0.5
      offsetY: 0.5
      offsetZ: 0.5
      speed: 0.1
    trail_particles:
      type: ""
      count: 5
      offsetX: 0.5
      offsetY: 0.3
      offsetZ: 0.1
```
<br>
10) Its done