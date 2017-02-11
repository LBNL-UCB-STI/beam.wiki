# Documentation of the Next Version of BEAM

## Configuration

We use [typesafe config](https://github.com/typesafehub/config) for our configuration parser and we use the [tscfg](https://github.com/carueda/tscfg) utility for generating typesafe container class for our config that we can browse with auto-complete while developing.

To use the configuration class, you need to specify two environment variables:

`BEAM_SHARED_INPUTS=/path/to/beam-developers/model-inputs/`
`BEAM_OUTPUTS=/path/to/your/preferred/output/destination/`

Then you can make a copy of the config template under:

`src/main/resources/config-template.conf`

and start customizing the configurations to your use case.

To add new parameters or change the structure of the configuration class itself, simply edit the `config-template.conf` file and run the gradle task:

`gradle buildConfig`

This will generate a new class `src/main/scala/beam/metasim/config/BeamConfig.scala` which will reflect the new structure and parameters.


