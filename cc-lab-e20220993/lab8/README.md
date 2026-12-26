# Cloud Lab 8 Submission — Cost Estimation

Copy this template to `cc-lab-YOUR_ID/lab8/README.md` in your own repository. Follow [the instructions](lab8-instruction.md). Put your screenshots in `lab8/images/` and your CSV export in `lab8/estimate.csv`.

- **Student name: Loeng Pheaktra**
- **Student ID: e20220993**
- **Date completed: 12/26/2027**
- **Public estimate link:** <paste the link from the Share dialog here> https://calculator.aws/#/estimate?id=c68a5fb964dfe8a9bbdb26d1d6f819360ecb9b58
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | | |
| Amazon EC2 | | |
| Amazon RDS for MySQL | | |
| **Total** | | |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.
2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?
3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?
4. Why is it useful to estimate the cost of an architecture **before** deploying it?

## Answer

1. Amazon RDS for MySQL costs the most because it uses Multi-AZ, which runs a backup database at the same time and doubles the price
2. Changing to Single-AZ cuts the RDS cost almost in half. The downside is if the database goes down, there is no backup to take over automatically, so your app goes offline
3. You only pay for the 2nd EC2 instance during busy hours. Running 2 instances all day and night costs more because you pay for extra power you don't need when traffic is low
4. It helps you know the price before you build, so you can stick to your budget and avoid surprise bills

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.