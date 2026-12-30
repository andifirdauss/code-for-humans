# Package the application once

Read the project's Dockerfile, build context, ignore rules and deployment settings together. The image is the packed shipment; runtime settings tell it where to go. Don't introduce containers just to change a business rule.

**Example.** An invoice service builds locally but release 42 can't render PDFs. The developer's source mount contains the invoice template; the published application doesn't. Check the publish output first. Include the required template there rather than copying the whole repository into the image or mounting a developer directory in production.

Use the project's compatible build and runtime images. In a multi-stage build, restore dependencies from the manifests and lockfiles before copying frequently changing source when the build permits. Copy the published output into the runtime stage. Keep local credentials out of the build context. Use a build secret mount for a private feed, not a build argument. Supply environment-specific settings at startup.

**Check the shipment.** Start the final image as the intended non-root user without source mounts. Render invoice 1001 and verify its amount and template, not just a successful health check. Check that the process can write temporary files without making the application directory writable. Promote the tested image by digest rather than rebuilding it for each environment.

Docker references: [Build practices](https://docs.docker.com/build/building/best-practices/) and [Build secrets](https://docs.docker.com/build/building/secrets/).
