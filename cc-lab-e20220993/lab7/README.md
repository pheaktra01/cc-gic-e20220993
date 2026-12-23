# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name: Loeng Pheaktra**
- **Student ID: e20220993**
- **Learner Lab user name:LOENG_PHEAKTRA**
- **Date completed: 12/23/2026**

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.
3. What does a mapping template do? Use your GET template as the example: where does each value come from?
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

## Answer

1. Because the primary key is both Name and Color. As long as the combination is different, DynamoDB treats them as separate items.
2. DynamoDB's API expects a POST request with a JSON body to run actions like GetItem. API Gateway translates our GET into a POST for DynamoDB.
3. It converts the incoming request into the JSON format DynamoDB needs:
- TableName: hardcoded as "Fruits"
- Name: from the path parameter {name}
- Color: from the query parameter ?color=
4. It failed with an error because color is marked as required and is needed as the sort key to find the exact item.
5.
- Advantage: Simpler, faster, and cheaper with no server or Lambda to manage.
- Limit: Hard to do complex logic or validation without Lambda.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.