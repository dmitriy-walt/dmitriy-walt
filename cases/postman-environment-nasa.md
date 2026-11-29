# Case Study: Working with Environment Variables in Postman

**Project:** NASA API Practice (Self-Study)
**Date Completed:** November 2026
**Tools Used:** Postman / JavaScript (Tests) / JSON.

---

## 📝 Project Context & Overview
The goal of this practice was to learn how to chain requests in Postman using Environment Variables. Instead of manually copying data (like IDs) from one request to another, I used JavaScript to automatically extract the data and save it to an environment variable.

## 🛠 My Approach & Deliverables

### 1. Creating the Environment
I created an environment called **`QAQC`** with a variable named `APOD-POST-ID`. This variable acts as a temporary storage for the ID returned by the API.

### 2. Executing the Request
I sent a `GET` request to the NASA API endpoint:
`https://science.nasa.gov/wp-json/wp/v2/apod-basic/?api_key=DEMO_KEY`

The request returned a `200 OK` status and a JSON response.

### 3. Extracting Data (Tests Script)
To extract the ID from the response body and save it to the environment, I wrote the following script in the "Tests" tab:

```javascript
const jsonData = pm.response.json();
pm.environment.set("APOD-POST-ID", jsonData[0].post_id);
```

### 4. Verifying the Variable

After the request was sent, I checked the QAQC environment, and the variable APOD-POST-ID was successfully populated with the value 1523750.

## 📸 Proof of Work

*(Screenshots of the Postman interface)*

** 1. Postman API data: **
![Postman data] (./images/proof-postman-api-data.png)

** 2. Request with Tests Script: **
![Postman Request] (./images/proof-postman-environment-request.png)

** 3. Populated Environment Variable: **
![Postman Environment] (./images/proof-postman-environment-value.png)

##💡 Conclusion

This exercise taught me how to make API tests dynamic. By using environment variables, I can write a sequence of requests where each step depends on the data from the previous step. This is a crucial skill for building automated end-to-end API tests.
