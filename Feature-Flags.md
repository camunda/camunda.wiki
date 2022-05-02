# Adding a Feature Flag

To add a feature flag look at `FeatureFlags` and follow the instructions in the comment at the top of the class.

# Lifecycle of a Feature Flag

1. When introducing a new feature flag the default value should be set to `false`. This way, the feature is disabled for all users who do not change their configuration.
1. Second, it should be set to `true` for internal tests (unit tests, integration tests, benchmark tests, QA runs)
1. Next, we will gradually roll out the feature in dev and int environments

tbd

1. Penultimate step is to set the feature flag to `true`
1. Last step is to remove the feature flag altogether

# Changing Feature Flags in Camunda Cloud

tbd