
<p align="center">
    <a href="https://github.com/biensupernice/krane">
        <img align="center" src="https://repository-images.githubusercontent.com/261040487/20a67f80-e60c-11ea-81d8-3a97674f698e" width="700"/>
    </a>
</p>

Krane is an open-source project inspired by [now](https://vercel.com/), [exoframe](https://github.com/exoframejs/exoframe), [render](https://render.com/), [dokku](http://dokku.viewdocs.io/dokku/), to easily deploy containerized services to the cloud.

Krane provides the framework that can be installed on an inexpensive linux server on any cloud. The [cli](https://github.com/biensupernice/krane-cli) is how you communicate to krane and manage your services.

**Why:** Provide an open-source solution for deploying and managing containerized applications in an affordable, self-hosted way.

**Alternative solutions:**
- [now](https://vercel.com/): No longer maintained, changed to Vercel.
- [snow](https://github.com/snowjs/cli): Unmaintained, k8s, cheapest DO hosting $14
- [render](https://render.com/): Not self-hosted, $7 per app, very mature
- [dokku](http://dokku.viewdocs.io/dokku/): Mini Heroku, extensive setup, tons of functionality
- [exoframe](https://github.com/exoframejs/exoframe): Maintained, easy to set up, runs on any server, does not use official docker client
- [k3s](https://github.com/rancher/k3s): Production-ready lightweight k8s cluster, easy to set up, leverages the k8s ecosystem/tooling - kubectl, kubelet, components like pods/services/deployments, etc...