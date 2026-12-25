# Internship Cloud Portfolio

A responsive static portfolio used to practice the internship track topics: AWS hosting, Git/GitHub, Docker, and GitHub Actions.

## Preview locally

Open `index.html` in a browser. Before publishing, replace the `hello@example.com` placeholder with a contact address you are comfortable sharing publicly.

## Week 1: AWS S3 static website

This site is static, so it can be hosted from an S3 bucket. First check your AWS account plan and current Free Tier credits/usage in Billing and Cost Management. Keep this project within your authorized $0 out-of-pocket limit. Do not upgrade the account or use paid services. S3 static website hosting uses a public website endpoint; only publish these public portfolio files, never credentials, private documents, or personal records. If the free plan or credits do not cover the deployment without charges, do not create the resources and ask for a different approved path.

1. Use a unique bucket name in a region you select.
2. Upload `index.html`, `styles.css`, and `app.js` to the bucket root.
3. Enable static website hosting with `index.html` as the index document.
4. Only if the account plan and cost screen confirm no out-of-pocket cost, set the minimum read-only website access that allows `s3:GetObject` for the site files. Never grant public write or list access. S3 website endpoints do not provide HTTPS by themselves.
5. Open the website endpoint in a browser and check the home page and styles.
6. Record the endpoint in your task notes. Delete the bucket and disable website hosting after the demonstration if you do not need it.

Do not put AWS credentials in this repository or in the website. No deployment credential is needed to upload files through the AWS Console.

## Week 2: Git branch exercise

See [docs/git-workflow.md](docs/git-workflow.md) for commands to initialize the repository, commit, create a feature branch, merge it, and push it to GitHub.

## Week 3: Docker

Build and run the site locally:

```sh
docker build -t internship-portfolio .
docker run --rm -p 8080:8080 internship-portfolio
```

Open `http://localhost:8080`. Stop the container with `Ctrl+C`.

## Week 4: GitHub Actions

The workflow at `.github/workflows/ci.yml` runs on pushes and pull requests to `main`. It builds the Docker image, starts the container, and checks the returned page title. The workflow uses no cloud credentials.

## Project structure

- `index.html`, `styles.css`, `app.js`: responsive static portfolio
- `Dockerfile`, `nginx.conf`: Nginx container serving the portfolio on port 8080
- `.github/workflows/ci.yml`: automated image build and HTTP smoke test
- `docs/git-workflow.md`: Week 2 branch exercise

## AWS concepts to explain

- **EC2:** virtual servers in AWS.
- **S3:** object storage; it can serve a static website.
- **IAM:** controls which users and services can access AWS resources.
- **Security group:** a virtual firewall for EC2 network traffic.

## Before sharing

Remove the `hello@example.com` placeholder or replace it with a public contact address you chose. Do not include offer letters, credentials, account IDs, private keys, or other private information.


## Optional: publish the image to Docker Hub

If you have Docker Desktop and a Docker Hub account, sign in and publish the local image. Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username; do not put a password or access token in the command or README.

```sh
docker login -u YOUR_DOCKERHUB_USERNAME
docker tag internship-portfolio:latest YOUR_DOCKERHUB_USERNAME/internship-portfolio:latest
docker push YOUR_DOCKERHUB_USERNAME/internship-portfolio:latest
```
