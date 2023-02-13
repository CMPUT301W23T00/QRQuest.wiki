# Profile

### ProfileActivity
| **Responsibilities**                                               | **Collaborators**  |
| -------------------------------------------------------------------| -------------------|
| Displays QR Codes scanned by an account                            | AccountCollection  |
| Displays the username and contact information of the player        |                    |
| Displays player ranking for the highest scoring unique QR code     |                    |
| Displays sum of scores of QR Codes scanned by the player           |                    |
| Displays total number of QR Codes scanned by the player            |                    |
| Displays highest and lowest scoring QR Codes scanned by the player |                    |

### ProfileController
| **Responsibilities**                                               | **Collaborators**|
| -------------------------------------------------------------------| ---------------- |
| Allows the player to comment on QR codes scanned by other players  | ProfileActivity  |

### ProfileSearchActivity
| **Responsibilities**                                             | **Collaborators**  |
| -----------------------------------------------------------------| -------------------|
| Allows the player to search for other players by unique username | AccountCollection  |

### AccountController
| **Responsibilities**                                          | **Collaborators**  |
| --------------------------------------------------------------| -------------------|
| Allows the player to decline recording geolocation            | AccountCollection  |
| Allows the player to change username                          | QRCodeModel        |
| Allows the player to add and remove QR Codes on their account |                    |

### AccountCollection
| **Responsibilities**                                        | **Collaborators**    |
| ------------------------------------------------------------| ---------------------|
| Stores the total amount of points accumulated by the player | LeaderBoardActivity  |
| Stores the unique device id of the player                   |  AccountController   |
| Stores the username and contact information of the player   |                      |

### LeaderboardActivity
| **Responsibilities**                                                                     | **Collaborators**  |
| -----------------------------------------------------------------------------------------| -------------------|
| Displays game-wide high-scores for the sum of scores for QR Codes scanned of all players | AccountCollection  |
| Displays game-wide high-scores for individual scores of QR Codes scanned of all players  | AccountController  |


# QR Code

## QRCodeModel
| **Responsibilities**                                 | **Collaborators** |
|------------------------------------------------------|-------------------|
| Displays name of the QR Code                         | PhotoModel        |
| Displays visual of the QR Code                       |                   |
| Displays score of the QR Code                        |                   |
| Displays player comment(s) about QR Code             |                   |
| Hashes QR codes                                      |                   |
| Displays which players have scanned the same QR Code |                   |

## QRCodeCollection
| **Responsibilities**                              | **Collaborators** |
|---------------------------------------------------|-------------------|
| Stores hashed QR Code                             | PhotoModel        |
| Receives incoming photos from the PhotoController | QRCodeModel       |
| Stores geolocation of QR Code                     |                   |
| Stores which players have scanned a QR Code       |                   |

## QRCodeActivity
| **Responsibilities**                                | **Collaborators** |
|-----------------------------------------------------|-------------------|
| Displays the location where the QR code was scanned | QRCodeModel       |
| Displays the image of the QR code which was scanned |                   |

## FeedActivity
| **Responsibilities**                                                                                             | **Collaborators** |
|------------------------------------------------------------------------------------------------------------------|-------------------|
| Displays a feed to browse QR codes scanned by other players                                                      | QRCodeActivity    |
| Displays the amount of points obtained for a given QR code, as well as how many points each QR code is now worth |                   |

# Camera

## CameraController
| **Responsibilities**                                                     | **Collaborators** |
|--------------------------------------------------------------------------|-------------------|
| Allows players to take photographs of a QR code/barcode                  | PhotoModel        |
| Allows players to choose between taking pictures of QR Codes or barcodes |                   |

## CameraActivity
| **Responsibilities**                                                      | **Collaborators** |
|---------------------------------------------------------------------------|-------------------|
| Allows players to cancel storing a photo                                  | CameraController  |
| Allows players to opt out of having a geolocation associated with a photo | PhotoModel        |

## PhotoModel
| **Responsibilities**                            | **Collaborators** |
|-------------------------------------------------|-------------------|
| Displays information about images taken         | CameraController  |
| Detects valid QR codes and barcodes             | QRCodeCollection  |
| Displays the location where the photo was taken | Location          |

## ImageCollection
| **Responsibilities**                  | **Collaborators** |
|---------------------------------------|-------------------|
| Stores information about images taken | PhotoModel        |

# Map

### MapActivity
| **Responsibilities**                    | **Collaborators**  |
| ----------------------------------------| -------------------|
| Displays geolocation of nearby QR codes | Location           |
| Displays current location of the player |                    |

### GeolocationController
| **Responsibilities**                                              | **Collaborators**  |
| ------------------------------------------------------------------| -------------------|
| Allows the player to search for nearby QR codes using geolocation | MapActivity        |

### Location
| **Responsibilities**                           | **Collaborators**     |
| -----------------------------------------------| ----------------------|
| Stores information about the player's location | GeolocationController |