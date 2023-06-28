# Low frequency

Below 0.05, depending on the freebayes version, even though the frequency is set to 1%, reported frequency with be limited to 5%. you may need to add the following options:

    --min-alternate-fraction 0.01

in the sequana config file of the sequana_variant_calling pipeline
