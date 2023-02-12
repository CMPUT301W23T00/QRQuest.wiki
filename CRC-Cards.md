# Profile

### ProfileActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Displays QR Codes scanned by an account  | AccountCollection  |
| Displays the username and contact information of the player  |  
| Displays player ranking for the highest scoring unique QR code  |  
| Displays sum of scores of QR Codes scanned by the player  |  
| Displays total number of QR Codes scanned by the player |  
| Displays highest and lowest scoring QR Codes scanned by the player |  

### ProfileController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Allows the player to comment on QR codes scanned by other players  | ProfileActivity  |

### ProfileSearchActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Allows the player to search for other players by unique username | AccountCollection  |

### AccountController
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Allows the player to decline recording geolocation | AccountCollection  |
| Allows the player to change username  |  QRCodeModel |
| Allows the player to add and remove QR Codes on their account |  

### AccountCollection
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Stores the total amount of points accumulated by the player | LeaderBoardActivity  |
| Stores the unique device id of the player  |  AccountController |
| Stores the username and contact information of the player |  

### LeaderboardActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Displays game-wide high-scores for the sum of scores for QR Codes scanned of all players | AccountCollection  |
| Displays game-wide high-scores for individual scores of QR Codes scanned of all players  |  AccountController |