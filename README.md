# Dissertation_COASTGUARD
This repository contains the edited COASTGUARD code used for my dissertation. This code was adapted from Muir's (2023) COASTGUARD repository, available at: https://github.com/fmemuir/COASTGUARD


# Changes to COASTGUARD
Below, changes made to the COASTGUARD repository for my dissertation project are summarised.

# Driver Template
A Dissertation_DriverTemplate.ipynb file was created to run the code. To create this, VedgeSat_DriverTemplate.ipynb was duplicated and the following changes were made:

Reordered and added numpy under "Import Python packages/modules".

Added Nugraha et al.'s (2026) Threshold tuning under "Vegetation Edge Settings".

These changes are also commented in the file. 

# Coast.py
Lines 718-720 returned a fields error. To solve this, GPT-5.4 Nano (OpenAI, 2026) and GPT-6 Luna (OpenAI, 2026) were used to generate code to fix this, lines 718-725 in this repository.  

A similar issue, lines 1004-1008 returned a fields error. To solve this, GPT-5.4 Nano (OpenAI, 2026) and GPT-6 Luna (OpenAI, 2026) were used to generate code to fix this, lines 1011-1018 in this repository.  


# Transects.py
To add  Theil-Sen estimator and Mann-Kendall significance tests to this file, Theil-Sen code from Hurst's (2026) CoastalMappingTools repository and Mann-Kendall tests were added using AI models GPT-5.4 Nano (OpenAI, 2026) and GPT-6 Luna (OpenAI, 2026). Changes made:

theilslopes was imported from scipy.stats, added at line 33.

Theil-sen estimator and Mann-Kendall significance tests were added to the function SaveIntersections(), lines 897-1293 in this repo.


# VegetationLine.py
Nugraha et al.'s (2026) threshold tuning code was added. The following changes were made to do this:

In the function extract_veglines(), FindShoreContours_WP becomes a switch, lines 221-225.

A new function, FindShoreContours_Fixed() is added, lines 1135-1161.



# Generative AI Statement
AI models GPT-5.4 Nano (OpenAI, 2026) and GPT-6 Luna (OpenAI, 2026) were used to help me generate code used to edit the COASTGUARD repository for my dissertation.

# Bibliography
Hurst, M. (2026) CoastalMappingTools. GitHub. Available at: https://github.com/mdhurst1/CoastalMappingTools (Accessed: 11 July 2026).

Muir, F. M. E. (2023). COASTGUARD. GitHub. https://github.com/fmemuir/COASTGUARD (accessed 17 May 2026).

Nugraha, I., Muir, F.M.E., Naylor, L.A. and Hurst, M.D. (2026). Extending a scalable satellite-based vegetation edge detection framework to diverse tropical coasts. Frontiers in Marine Science, 13. doi:10.3389/fmars.2026.1757991.

OpenAI (2026) ChatGPT (GPT-5.4 nano) [Large language model]. Available at: https://chatgpt.com/

OpenAI (2026) ChatGPT (GPT-6 Luna) [Large language model]. Available at: https://chatgpt.com/


