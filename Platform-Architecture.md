# ARHITECTURE
![Diagram of the INDIEVAULT PLATFORM with components including Video Ingestor, Video Orchestrator, App Backend, and App Frontend connected by arrows indicating data flow.](https://github.com/BusyBees-Filmmakers/Docs/assets/10382095/c222556b-0e90-4847-a536-8c442945b046)
## WEBSITE FRONTEND
The frontend of the website. Main interaction point of the platform.
## WEBSITE BACKEND
Service that contains API endpoints for the frontend to communicate with the rest of the website and 
## INGESTER
Handles importing of movies and saving them to video storage
## ORCHESTRATOR
Loads video from storage and sends it to the video backend that streams it to the frontend
## DATABASE
Database for users (filmmakers and viewers), video location, profile loader
## STORAGE
Storage of manifest files and segments of video files


