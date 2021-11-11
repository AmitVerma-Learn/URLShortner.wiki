# Technical design for a URL Shorten
## Functional Requirement:
* User should input a long URL and service should generate a shorter URL. _We are not considering custom short links by users in this solution._
* When user hits the shorter link our service should redirect to the original longer URL.

## Non Functional Requirement:
* It should be highly scalable & with low latency.
* The short links shouldn't be predictable.

# Assumptions:
* We are creating a short URL with 8 Char length
* 
# Scalable Architecture Design
![Scalable Architecture Design](https://github.com/AmitVerma-Learn/URLShortner/blob/457b3f751f8471aade03eedede29c9fcf490e28d/URLShortner.drawio.png)
### [62bit encoder- Python Code](https://github.com/AmitVerma-Learn/URLShortner/blob/457b3f751f8471aade03eedede29c9fcf490e28d/Encoder62.py)