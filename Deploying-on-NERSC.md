Deploying on NERSC

Note, the following assumes you have configured your NERSC account to use bash as your default shell. To configure this go to the [NERSC NIM site](https://nim.nersc.gov/) and "Actions" -> "Change Shell".

1. Log into system:
```bash
ssh <user>@cori.nersc.gov
```

2. Configure your bash environment if you haven't already done so. Add an environment variable to your bash profile by opening ~/.bash_profile.ext and adding these lines:
```bash
export DIR=/project/projectdirs/m1927
export BEAMLIB=/project/projectdirs/m1927/beam/beamlib
```
The first gives you a handy way to jump into our project directory (e.g. "cd $DIR") the second is what gradle will use to find the matsim static jar file. 

3. Go to shared project directory:
```
cp /project/projectdirs/m1927/beam/
```

4. Build and deploy model if necessary (if new changes have occurred):
```bash
./build-beam.sh
```

5. Submit job to batch schedule
```bash
cd batch
sbatch sf-bay.sl
```

6. Monitor job
```bash
sqs
```