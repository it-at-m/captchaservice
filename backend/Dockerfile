# For documentation see https://jboss-container-images.github.io/openjdk/
FROM registry.access.redhat.com/ubi10/openjdk-25-runtime:1.24-42@sha256:21c2251e4f3a405eaed17b50a4d844b4d8603bd56c6ccd4023bea844a0048827

# Copy runnable jar to deployments
COPY target/*.jar /deployments/application.jar
