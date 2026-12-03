# Template Documentation and Data Management Plan
Meredith C. Schuman
Remember, data include metadata!

## Where do I store my files?
- How and where are my files backed up and archived?
My files are stored on my laptop locally. They are also backed up on OneDrive, which synchronizes automatically everytime I start my laptop. They are also stored on Github(commit and push).

- How do you ensure that files are never without a backup?
I make sure to synchronize often, especially after a long day of work or after an important step has been completed.

- How do you ensure that there are back-ups and an archive over the longer term?
Ideally I would also have a physical external storagedevice like a hard drive or a USB, which I would use to store a copy frequently, currently I don't do that though.

- How do you implement version control? https://git-scm.com/book/ms/v2/Getting-Started-About-Version-Control
Git is used for version control. OneDrive also has a feature which is somewhat reliable, but github is easier to manage in this case as it is a coding project. I use a separate branch (assignment_17_18_branch), from which I commit often.

## How are my processes documented?
- Where do you document your / the project’s “data story” so that others can understand? This includes motivation and reasoning, scope, research questions, hypotheses, tests, and essential references and input (appropriately credited and cited). 
In this case the provided DataStoryTemplate (renamed XXXXXXXXXXXXXXXXXXXX). Additional information is also in the README

- Where do you document any required permission to use or share data and other materials?
In the README, or the DataStoryTemplate (renamed XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX) 
You could also use a separate file names PERMISSIONS.md in more involved projects.

- Where do you document your exact protocols including all required materials and their sources, models, serial numbers, etc.? (Even if you use “the same” protocol, it might be slightly changed in each case to accommodate specific aspects of the samples or dataset, or you might use a different instrument, etc.)
Things like used versions of programs and packages would be documented at the beginning of the codefile used, in the README, or in this case also in the DataStoryTemplate (renamed XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX)

## How are the integrity and traceability of my data and analyses ensured?
- How do you ensure explicit and reproducible data curation and analysis (ideally using well-documented scripts including environment(s))?

- How do you ensure the integrity of your raw data, i.e., that raw data are not modified?
Only ever work on copies, and make sure the original data is backed up. It is also advisable to use different versions, ex. data_raw and data_clean.

- How do you make clear which is the current version, which are the raw data, which stage of processing is which, and so on?
You can do that by naming things properly and comenting your code. 

- When and how do others check your work for mistakes?
For larger projects it is advisable to document feedback. It might be smart to also use something like different branches before implementing it to make sure nothing is broken accidentally.

- When and how do you check whether someone else can reproduce your work?
When? At the end of the project for sure, and along the way if you think it is necessary. It would be good to have someone with a different operating system test it for example to rule out such version conflicts. 
Clear documentation of the used versions and packages is very important for reproducibility. uv could be used to transmit this information efficiently for example. (.venv file in the folder)

## How do you make your data and documentation FAIR?
https://www.go-fair.org/fair-principles/
- Findable: Descriptive File names, clear folder structure, detailed metadata
- Accessable: accesible repositories, clear instructions how to find them (if access has to be restricted (ex. medical data for patients) it is clearly documented)
Interoprable: CSV,TXT etc. used as they are widely used and therefore Interoperable
Reusable: detailed data, clear documentation

## How do you ensure compliance with CARE principles / equitable access and benefit-sharing?
https://www.gida-global.org/care
Collective Benifit: finidings should be made public where appropriate so others can benifit
Authority to Controll: respect Liscensing agreements and restriocions (ex. data providers, relevant people)
Responsability: clear documentation of origin, limitations and ensuring the results are clear and not misrepresented
Ethics: respecting privacy, confidentiality and ethical standards. attention should be payed to pottential negative consequences of collecting, analysing and sharing the data
