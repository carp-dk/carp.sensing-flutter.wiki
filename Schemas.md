CARP Mobile Sensing make extensive use of `schemas` to achieve higher-level functions. From version 0.3.0 the following schemas were introduced:

  * [Sampling Schema](#sampling-schema)
  * [Privacy Schema](#privacy-schema)

# Sampling Schema

As outlined in the [Domain Model](Domain-Model), sampling is configured by specifying a [`Measure`]() for each measure to be done. However, it can be tedious to specify all the details of the many different measures and it is, furthermore, not easy to know all of the nitty-gritty details of configuring probes (via measures). What is, for example, a good sampling frequency for accelerometer data? Or, what is a good window for bluetooth scanning? 

A [`SamplingSchema`]() is an easy way to configure sampling. 

# Privacy Schema