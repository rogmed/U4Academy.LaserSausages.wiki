Filter example to be used with students. The example is from [here](https://u4nextsandbox2-studio.unit4rd.com/editor/ee3fa1ee-1669-46b9-9e2e-c11321e66ecd).

## DATASOURCE

### ds1 - API with the data:

- URL: https://my-json-server.typicode.com/jpporcel/fake_customers_data/customers?company_like={ds2.filter}

![image.png](/.attachments/image-5ce031a6-2e6d-4b2b-8db9-53c3d92db83d.png)

### ds2 - filter:
```json
{
  "id": 0,
  "filter": "",
  "customerGroup": ""
}
```

### ds3 - Customer by ID

- URL: https://my-json-server.typicode.com/jpporcel/fake_customers_data/customers?id={ds2.id}

## CANVAS

We have a filter and a dropdown with the students. Example:
![image.png](/.attachments/image-3ed6400a-e6f9-42af-8e40-e2c4e18d1483.png)

### Filter (Text input)

- Value: {ds2.filter}

### Customers (Select)

- Options: {ds1}
- Value field: {id}
- Display field: {company}
- Value: {ds2.id}

### Fields (Text input) to be populated when we choose a customer. (Ex: name)

- Value: {ds3[0].name}
