# Components and Design

Syllabally is currently hosted on Google Cloud Platforms.

The core application is a NextJS application. It is containerized using Docker and deployed to Google Cloud Run.

The primary database for the application is hosted on Google's Firebase. This database is responsible for hosting user credentials for authentication, as well as metadata for all user-uploaded files.

User-uploaded files are hosted in Google Cloud Storage.
