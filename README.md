# My Developer Portfolio Site

## 1. Project Overview
This repository contains my personal responsive, terminal-themed professional portfolio website built using a clean, decoupled architecture (`index.html` and `style.css`). I built this site to serve as a live interactive resume showcasing my core competencies in CRM systems engineering, data pipelines, cloud infrastructure, and AI engineering framework optimization. I containerized the entire environment using Docker to guarantee a uniform build pipeline across my local development environment (WSL 2) and my cloud deployment targets (such as AWS EC2 instances).

---

## 2. Dockerfile Explanation
I utilized a lightweight production `Dockerfile` to build my application pipeline. Below is a breakdown of each instruction I used:

* **`FROM nginx:alpine`** I initialized my build stack using the official, highly optimized Nginx image based on the minimalist Alpine Linux distribution. This minimizes the final attack surface and image footprint.
* **`COPY index.html /usr/share/nginx/html/`** I copied my primary structural HTML configuration file into the default Nginx public-facing directory where the engine serves static web assets.
* **`COPY style.css /usr/share/nginx/html/`** I injected my core design layout system and global CSS variable definitions into the server directory so it can be correctly loaded by the client browser.
* **`COPY 629738367_2726315457767243_6447268800463382477_n.jpg /usr/share/nginx/html/`** I transferred my profile portrait graphic asset directly into the Nginx deployment path to prevent broken image tags in my layout.

### Alternative Configuration I Considered:
```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html/
```

## 3. Build Instructions
To compile my application code and bake my local static files into a single immutable Docker image tag, I executed the following command inside my WSL terminal directory:

```bash
docker build -t portfolio-site .
```

## 4. Run Instructions
To deploy my containerized environment locally and expose the server stack to my external web channels, I ran the following daemon command:

```bash
docker run -d -p 8080:80 --name portfolio-site portfolio-site
```

### Breakdown of the Flags I Used:
- **`-d`**: Detaches the execution thread to run the web server continuously in the background.
- **`-p 8080:80`**: Maps my local host port 8080 directly into the Nginx internal container server engine port 80.
- **`--name`**: Assigns a static identifier string to prevent arbitrary name generations so I can easily track my container.

## 5. Verification
To fully verify that my system stack is healthy, I captured and embedded the following visual validations:

### Docker Image Created Successfully
I verified this using my terminal commands (`docker images`) and checked my local Images tab view inside Docker Desktop to ensure portfolio-site exists with a valid Image ID.

### Running Container
I verified that the container was running using my terminal engine indicators (`docker ps`) and verified via the Containers view in Docker Desktop, confirming a status of Up (healthy) and an active port binding allocation on 8080:80.

### Portfolio Website Displayed in Browser
I launched my web browser, navigated to http://localhost:8080, and verified that my typography layout, visual stylesheets, and my vertical sidebar profile portrait render perfectly.

## 6. Challenges Encountered

### Challenge A: Port 8080 Network Binding Allocation Conflicts
**Issue I Encountered:** When I tried to run my runtime script, it raised an immediate daemon connectivity error: `Bind for 0.0.0.0:8080 failed: port is already allocated`.

**How I Resolved It:** I identified that an existing process or an uncleared, orphaned container instance from a previous run was holding port 8080 hostage. I resolved the problem by opening Docker Desktop, locating the conflicting engine thread under my Containers tab, clicking Stop, and executing a hard purge using the Trash Can (Delete) tool to free up the port.

### Challenge B: Container Name Namespace Duplication Conflicts
**Issue I Encountered:** Docker threw an explicit runtime halt stating: `Conflict. The container name "/portfolio-site" is already in use`.

**How I Resolved It:** I discovered that Docker retains historic data for stopped containers containing identical configuration metadata strings. I fixed the conflict by passing an automated force-delete parameter sequence directly into my terminal stream before initializing my rebuild:

```bash
docker rm -f portfolio-site
```

### Challenge C: Missing Styling on Split File Layouts
**Issue I Encountered:** When I pulled my CSS styles out of an internal style block in my index.html file and into an external file framework (style.css), my initial application layout lost all of its styles during the local container instantiation.

**How I Resolved It:** I patched my localized project layout constraints by ensuring the link tag in my index.html precisely referenced the stylesheet. I then directly updated my Dockerfile architecture layers to explicitly execute a COPY block for style.css into /usr/share/nginx/html/ so Docker would bake the file into the build.
