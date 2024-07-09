### Challenge Task #1: Database Design and Querying

#### Database Schema Design:

Design a MySQL database schema that can store DAF fee ranges effectively. Our goal is to store fee ranges in single cells for each DAF in our database. Storing data in JSON format may make it possible to call range values.

**Fee Ranges Explained:**
- Minimum and Maximum Values: Specifies the range of DAF sizes for which the fee applies. For example, a fee range might apply to DAFs between $0 and $25,000, and another fee range might apply to DAFs between $25,000 to $100,000.
- Corresponding Fees: The fee amount associated with the range. This could be a percentage of the DAF size or a fixed fee.
- Fee Type: Indicates whether the fee is a percentage or a fixed amount.
- Effective Date: The date from which the fee range is applicable.
- Description: Any additional notes or details about the fee range.

**Requirements:**
- Suggested Fields: `fee range`, `fee_type`, `effective_date`, `description`.
- Schema: Create a schema that handles various DAF account sizes and their respective fees.
- Data Integrity: Ensure the database schema can handle null values and has constraints to maintain data integrity.
- Documentation: Provide documentation explaining the schema and the relationships between tables.

**SQL Queries:**
- **Query 1:** Write a query to retrieve the top ten DAF fees for a given DAF account size (e.g., $25,000).
- **Query 2:** Write a query to list all DAF fees ranked from highest to lowest.

**Documentation:** Include comments in your SQL scripts explaining each step.

**Submission:** Share your SQL schema file, the SQL queries, and any additional documentation by your chosen deadline to caliya@markdalemanagement.com
