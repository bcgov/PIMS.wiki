# Problem Statement
When retrieving data from the BC Assessment API for a point on the map, it returns all possible folios from properties at that location.

For locations with only a single property, this is not an issue. For locations with multiple overlapping parcels, there is no property of the BC Assessment data that allows PIMS to match folios to parcels.

# Solution
The BC Data Catalogue contains a cross-reference (XREF) table that matches PIDs (attached to parcels) to Jurisdiction Codes and Roll Numbers (attached to folios), but because they do not offer unrestricted access via an API, PIMS must store a copy of this table in order to match parcels and folios.

The table name is `jur_roll_pid_xref`. When a request for a parcel in PIMS is made, the XREF table is queried by the PID to find the matching Jurisdiction Code and Roll Number. The frontend then uses this information to render the correct data from BC Assessment.

# Risk

Due to the constantly updating nature of parcels and folios in BC, this dataset becomes out of date very quickly. It is possible that a few records may be updated each day, making the local XREF table more and more out of date.

The chances that this will affect the end user are low. A very small subset of Administrator users have access to the BC Assessment data, and the chances of needed the data for one specific parcel is less than 1 in 2.1 million based on the number of possible parcels.

# Update Procedure

This data should be periodically updated according to a schedule agreed upon by the Product Owner and the IMB development team.

Follow these steps to update the XREF data:

WORK IN PROGRESS

<img width="495" alt="image" src="https://github.com/user-attachments/assets/100d5d1a-a9a4-46eb-a9ff-b2af1b3992c7">
<img width="540" alt="image" src="https://github.com/user-attachments/assets/e13584a1-bb5b-45c4-8ee1-d8eb7338dff4">


<img width="1121" alt="image" src="https://github.com/user-attachments/assets/e530f0a0-257b-46a4-b015-77e287014f5b">

<img width="779" alt="image" src="https://github.com/user-attachments/assets/d4ce5aa4-6bcc-43e6-a750-70b4a786867a">

<img width="1064" alt="image" src="https://github.com/user-attachments/assets/323897ce-26bd-441e-bef4-786e58210de8">

