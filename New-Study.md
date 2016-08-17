To change the system to create html files for a new study there are a few changes that need to be made.

# Config File

The config files called something like config.ini has several variables that need to be changed.

## Project Details

The project `name` sets the main title on the html pages. The `short_name` sets the file paths for templates and html outputs.

The `colour_hex_primary` and `colour_hex_secondary` will allow the sites colour scheme to be changed in one place. The primary colour is the main colour used for the sites top bar and other headings. The secondary colour is used on some graphs.

## API Keys

It might make sense to use different API keys for different studies depending on the request quotas for the different APIs. For some APIs, e.g. google maps, the quota is for your google account not individual API keys so having separate API keys on the same account will not help (Look at the [Maintenance Instruction](https://github.com/OllyButters/papers/wiki/Maintenance-Instructions) page for instructions on how to get google API keys).

## Metrics

For some calculations on the metrics page the `metrics_study_start_year` and `metrics_study_current_year` need to be set appropriately.



To set up a new study you need to create a new folder for the study in `/config/templates`.

# Files to change
config.ini  
colour_scheme.css  