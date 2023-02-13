# QR Code

## QRCodeModel
| **Responsibilities**                              | **Collaborators** |
|---------------------------------------------------|-------------------|
| Shows name of QR Code                             | PhotoModel        |
| Shows visual of QR Code                           |                   |
| Shows score of QR Code                            |                   |
| Shows player comment(s)                           |                   |
| Hashes QR codes                                   |                   |
| Shows which players have scanned the same QR Code |                   |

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
| Show players a feed to browse QR codes by other players                                                          | QRCodeActivity    |
| Displays the amount of points obtained for a given QR code, as well as how many points each QR code is now worth |                   |