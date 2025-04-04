# Features made by [Mehdi HZ](https://github.com/mehdihz2003)
## Live Update
Whenever changes occur in the `messages` endpoint in Firebase, a higher-order function is triggered to update the displayed messages in real time. This ensures a smooth and seamless user experience when interacting with the website.
## Profanity Filter
When a user posts a message, it is processed by a function that scans for profanity. If any profanity is detected, each letter in the offending word is replaced with an asterisk (`*`).
# Features made by [Leon DE](https://github.com/leondenengelsen)
## Drag and Drop Eraser
I created an eraser element that users can drag onto a post-it note to delete it. This makes the UI feel more playful and tactile, like erasing something physically.
## Post-It random rotation
To give each post-it a unique but consistent tilt, I wrote a function that uses the Firebase-generated ID to calculate a small rotation angle. Instead of using true randomness, I hash the ID so that the same post-it always has the same rotation even after reloading. This keeps the board looking playful and dynamic while maintaining consistency.
## Color Picker
The color picker lets users choose a background color for their post-it notes. When a color is selected, it’s stored in a hidden <div> so the script can easily access it when creating new notes. When a post-it is added, the selected color is also saved as part of the note’s data in Firebase. This way, the correct color is applied every time the board loads, keeping the visual layout consistent across sessions.
# Features made by [Matti W](https://github.com/mattiwalli)  
## Like and Dislike
I created a like and dislike system for messages, where users can express their preferences. Each time a user likes or dislikes a message, the data is updated in real-time in Firebase, ensuring that the feedback is stored and reflected across all devices instantly.
## Rotation animation 
I added animations using anime.js to make the page more dynamic. These animations help create smooth transitions and effects, enhancing the user experience by making the interface visually engaging and interactive
## Dark mode
I implemented a dark mode toggle button that allows users to switch between light and dark themes. This feature improves readability and reduces eye strain, providing a more comfortable viewing experience in different lighting conditions.
## Reset Button
This feature adds a button that allows users to remove all messages from the project board at once. It's useful for clearing out old or unnecessary messages, making it easier to keep the board organized and focused on current tasks and discussions.
# Contributors from other groups
## Features made by [Kimiya MF](https://github.com/Kimiya777)
### Audio
Audio is played when posting a new message
### Ban usernames
Pressing on the user of a post-it makes a ban button appear. Pressing the ban button adds the user to an endpoint in Firebase that keeps track of banned users. Banned users cannot post messages. This only applies for the username itself and not a client.
### New messages highlight
Messages no older that an hour have a New tag attached to them. The tag disappears after an hour.
## Feature made by [Linn AS](https://github.com/munchkin870411)
### Search for user or content
Using a search bar at the bottom of the screens allows user to filter post-it messages based on either username or content of the post-it message. There is no need to press enter on a button as the search is done dynamically after input.
## Feature made by [Ida L](https://github.com/MetalMuffin)
### Fireworks when posting messages
Fireworks are displayed when posting a new message
## Feature made by [Marcel C](https://github.com/Marvelmta)
### Emoji panel
An emoji panel appears next to the input fields which allows the user to use emojis in their messages