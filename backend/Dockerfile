# For documentation see https://jboss-container-images.github.io/openjdk/
FROM registry.access.redhat.com/ubi10/openjdk-25-runtime:1.24-24@sha256:d27eba629bc61ce4cd0f27ba0e922a55f1baa829afbafab6bcaf7933bfcace06

# Copy runnable jar to deployments
COPY target/*.jar /deployments/application.jar
