\# Boundary Value Analysis and Equivalence Partitioning



\*\*Purpose:\*\* Examples of two black-box test design techniques used to reduce the number of test cases while keeping good coverage.



\## Example 1: Age Field



\*\*Requirement:\*\* The age field accepts whole numbers from 18 to 60 (inclusive).



\### Equivalence Partitioning



| Partition | Range | Type | Sample Value |

|-----------|-------|------|--------------|

| P1 | Less than 18 | Invalid | 10 |

| P2 | 18 to 60 | Valid | 35 |

| P3 | Greater than 60 | Invalid | 75 |

| P4 | Non-numeric input | Invalid | "abc" |

| P5 | Empty input | Invalid | (blank) |



\### Boundary Value Analysis



| ID | Input | Expected Result |

|----|-------|-----------------|

| BV01 | 17 | Rejected (just below minimum) |

| BV02 | 18 | Accepted (minimum) |

| BV03 | 19 | Accepted (just above minimum) |

| BV04 | 59 | Accepted (just below maximum) |

| BV05 | 60 | Accepted (maximum) |

| BV06 | 61 | Rejected (just above maximum) |



\## Example 2: Password Length



\*\*Requirement:\*\* The password must be between 8 and 16 characters long.



\### Equivalence Partitioning



| Partition | Range | Type | Sample Value |

|-----------|-------|------|--------------|

| P1 | Fewer than 8 characters | Invalid | "abc123" (6) |

| P2 | 8 to 16 characters | Valid | "Passw0rd123" (11) |

| P3 | More than 16 characters | Invalid | "Passw0rd1234567890" (18) |

| P4 | Empty input | Invalid |

