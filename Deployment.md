The deployment is handled in a Jenkins job.\
https://jenkins.library.cornell.edu/view/BCL-UP/job/bcl-up_server_container-deploy

Select "Build with Parameters".\
To deploy to integration, select **origin/dev** for GIT_BRANCH and **Integration** for DEPLOY_ENVIRONMENT.\
To deploy to production, select **origin/main** for GIT_BRANCH and **Production** for DEPLOY_ENVIRONMENT.\

When you click the **Build** button, it will start building the image, push to appropriate ECR repository and deploy ECS cluster.\
The integration server is at https://bcl-up-int.library.cornell.edu. \
The production server is at https://lookup.ld4l.org.
