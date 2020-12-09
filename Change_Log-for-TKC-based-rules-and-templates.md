
## Dec 2020 updates
* MBS item for dialysis
* Rheumatoid arthitis
* Clinic differentiation
* EID alternatives picked up as virtual attributes
* Fixed DM type 2 misclassification

## Oct 2020 updates
* Improved classification of RRT types, with improved discrepancy and chronology handling
* Improved consistency in aetiology
* Added virtual attributes for referrals and supportive care in careplan phenotypes
* Added thyroid , COPD, cancer (breast, prostate, lung, rcc, crc) with metastases phenotypes
* minor bug fixes
## Fix log
ISSUE261020-01	Biopsy and US not appearing in At Risk
FIX261020-01	At-risk of CKD now includes all excluding CKD & RRT. This was earlier limited to defined phenotypes

ISSUE261020-02	Information unavailable on source
No Fix exists	

ISSUE261020-03	Caresys ETL error
RadicalSys	Predicate malformed?

ISSUE261020-04	RRT misclassifcation in CAHS due missing episodes
FIX261020-04	Rule sensitivity adjusted with caveat in template

ISSUE261020-05	PD start stop days missing
FIX261020-05	Fixed template to inlcude start date for pd

ISSUE261020-06	Missing doses and duplication
No Fix		System overhead likely to reduce performance. Yield low for effort

ISSUE261020-07	Outpatient encounters
FIX261020-07	Already fixed in DEV

ISSUE261020-08	Transplant aetiology
FIX261020-08	removed restriction in aetiology for rrt=0

ISSUE261020-09	Sidepanel labtrak egfr not available
FIX261020-09	labtrak creatinine already present and appropriately handled by rman in algorithms

ISSUE261020-10	Transplant aetiology
FIX261020-10	Transplant aetiology shown as restriction removed

ISSUE261020-11	SLE missing date
FIX261020-11	fixed rule and template sle_fd

ISSUE261020-12	AVF missing in HD
FIX261020-12	avf virtual attribute inherited from ckd_access

ISSUE261020-13	incorrect classification when pdc removed
FIX261020-13	pdc explantation excludes rrt=2

ISSUE261020-14	renal supp care
FIX261020-14	virtual att in ckd_careplan and template created

ISSUE261020-15	user interface fixes
No Fix		RadicalSystems UI fixes

ISSUE261020-16	referrals
FIX261020-16	referral related attributes, virtual att and template created

ISSUE281020-01  careplan information for non-pcis shown which is not applicable
FIX281020-01    careplan info shown only for pcis using is_pcis_flag

ISSUE281020-02  edge case when hd happens on the day of transplant
FIX281020-02    changed to gte for rrt=3 va

ISSUE281020-03  Multiparity with renal transplant
FIX281020-03    Multiparity with renal transplant handling in RRT with tx_multi

ISSUE291020-01  Soft tissue infection
FIX291020-01    Added rule and template id_sti

ISSUE311020-01  Tg4620 
FIX311020-01    Improved sensitivity with assertion level handling

ISSUE071220-01  MBS item for dialysis
FIX071220-01    Added support in rrt 

ISSUE081220-01  EID unlinked despite name and DOB
FIX081220-01    Added dmg_eid_alt rule

ISSUE091220-01  Rheumatoid arthritis
FIX091220-01    added cd_rheum_ra

ISSUS091220-02  differentiate between enc_op
FIX091220-02    increased sensitivity in adminblocks to include 3 digits in att

ISSUS091220-03  DM type 2 misclassfication based on erroneous icd coding
FIX091220-03    Changed rule block cd_dm_dx dm_type_1 by prioritising ICPC