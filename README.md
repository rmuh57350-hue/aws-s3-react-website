# React Website Deployment on AWS S3

## Project Overview

This project demonstrates deploying a React application built with Vite using Amazon S3 Static Website Hosting.

The application is built locally, and the production build files are uploaded to an S3 bucket to make the website publicly accessible.

## Live Website

[View Live Website](http://react-s3-rashid-2026.s3-website.ap-south-1.amazonaws.com/)

## Architecture

```text
Developer
   |
   v
React + Vite Application
   |
   v
npm run build
   |
   v
Production Build (dist/)
   |
   v
Amazon S3 Bucket
   |
   v
S3 Static Website Hosting
   |
   v
Public Website
```

## AWS Services Used

- Amazon S3
- S3 Static Website Hosting
- S3 Bucket Policy
- Public Access Configuration

## Technologies Used

- React
- Vite
- JavaScript
- HTML
- CSS
- Git
- GitHub
- AWS S3

## Deployment Steps

1. Created a React application using Vite.
2. Installed project dependencies using `npm install`.
3. Generated production files using `npm run build`.
4. Created an S3 bucket in the Mumbai region (`ap-south-1`).
5. Enabled static website hosting.
6. Configured the bucket policy to allow public read access.
7. Uploaded the contents of the `dist/` directory to the S3 bucket.
8. Tested the deployed website using the S3 website endpoint.

## Deployment Issue and Solution

Initially, the website displayed a blank page because the `assets/` directory was not uploaded correctly.

The JavaScript, CSS, and image files returned `404 Not Found` errors.

**Solution:** Uploaded the complete `dist/` directory contents, including the `assets/` folder, while maintaining the correct directory structure.

## What I Learned

- Building a React application for production.
- Understanding the Vite build process.
- Deploying static websites using Amazon S3.
- Configuring S3 static website hosting.
- Managing public access through bucket policies.
- Troubleshooting missing JavaScript, CSS, and image assets.
- Using Git and GitHub for version control.

## Future Improvements

- Configure Amazon CloudFront for HTTPS delivery.
- Use Origin Access Control (OAC) with a private S3 bucket.
- Automate deployment using GitHub Actions CI/CD.

---

**Status:** Successfully deployed on Amazon S3.

