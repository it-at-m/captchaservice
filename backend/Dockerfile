# For documentation see https://jboss-container-images.github.io/openjdk/
FROM registry.access.redhat.com/ubi10/openjdk-25-runtime:1.24-47@sha256:67e0383a38906dce2af1eb93b284e9702eb6225a27be9db3bb2b537e5e9e321f

# Copy runnable jar to deployments
COPY target/*.jar /deployments/application.jar
