Deploying on NERSC

1. Log into system:

`ssh <user>@cori.nersc.gov`

2. Go to shared project directory:

`cp /project/projectdirs/m1927/beam/`

3. Build and deploy model if necessary (if new changes have occurred):

`./build-beam.sh`

4. Submit job to batch schedule

`cd batch
sbatch sf-bay.sl`

5. Monitor job

`sqs`