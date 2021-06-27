Currently the 'Model Update' process based on the validation split hyper-parameter randomly selects the 3D volumes for the validation. However, it is possible that a user is looking to fix the validation as they might be interested in observing the consistent performance improvements over a fixed set.

This can be done easily in the custom app that is being created by the user. The template for a custom app always has main.py. For e.g the specific use case of [Deepgrow Spleen App]( https://github.com/Project-MONAI/MONAILabel/blob/main/sample-apps/deepgrow_spleen/main.py), please observe the Line 99:

`# Datalist for train/validation`
`train_d, val_d = self.partition_datalist(self.datastore().datalist(), request.get("val_split", 0.2))`

The above line can just be replaced with the entire datastore being assigned to the training data list such as:
`train_d = self.datastore().datalist()`

`val_d = Give your own dictionary as a datastore {} here in the same format as in the datastore, make sure the keys are consistent as image and label`


