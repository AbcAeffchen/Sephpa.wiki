The parameter `pstlAdr` can be used in [Credit Transfer](https://github.com/AbcAeffchen/Sephpa/wiki/Credit-transfer) and [Direct Debit](https://github.com/AbcAeffchen/Sephpa/wiki/Direct-debit) files and provides an array of data. The valid keys differ between versions.

## New (pain.001.001.09, pain.008.001.08)

| Parameter (*optional*)   | Type [Default] | Description *[Note]*                             |
|:-------------------------|:---------------|:-------------------------------------------------|
| **ctry**                 | string         | Two-letter country code (upper case)             |
| **twnNm**                | string         | Town name                                        |
| *bldgNb*                 | string         | Building number                                  |
| *bldgNm*                 | string         | Building name                                    |
| *ctrySubDvsn*            | string         | country subdivision, e.g. state, region, county  |
| *dept*                   | string         | Department                                       |
| *dstrctNm*               | string         | District name                                    |
| *flr*                    | string         | Floor                                            |
| *pstBx*                  | string         | Postbox                                          |
| *pstCd*                  | string         | Postal code                                      |
| *room*                   | string         | Room                                             |
| *subDept*                | string         | Subdepartment                                    |
| *strtNm*                 | string         | Street name                                      |
| *twnLctnNm*              | string         | Town location name (within a town)               |

## Old (all other versions)

| Parameter (*optional*)   | Type [Default] | Description *[Note]*                   |
|:-------------------------|:---------------|:---------------------------------------|
| **ctry**                 | string         | Two-letter country code (upper case)   |
| *adrLine*                | string | array | An address [1]                         |

**Notes**
1. Either a string or an array of at most two strings.