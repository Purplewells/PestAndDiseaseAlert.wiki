Here's how to generate seed files and populate your database with test data using Sequelize CLI.
1. #### Ensure Sequelize CLI is Installed
if not yet installed 
```
npm install --save sequelize-cli
```
2. #### Create the seed files
You can run the following commands to generate the seeders:
```
npx sequelize-cli seed:generate --name demo-users
npx sequelize-cli seed:generate --name demo-farmers
npx sequelize-cli seed:generate --name demo-alerts
```

#### Edit the seed files
##### seeders/[timestamp]-demo-users.js
```
'use strict';

module.exports = {
  async up (queryInterface, Sequelize) {
    return queryInterface.bulkInsert('Users', [
      {
        name: 'Admin User',
        email: 'admin@example.com',
        password_hash: 'hashedpassword123', // Replace with bcrypt-hashed password
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Field Officer',
        email: 'field@example.com',
        password_hash: 'hashedpassword456',
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ]);
  },

  async down (queryInterface, Sequelize) {
    return queryInterface.bulkDelete('Users', null, {});
  }
};
```
##### seeders/[timestamp]-demo-farmers.js
```
'use strict';

module.exports = {
  async up (queryInterface, Sequelize) {
    return queryInterface.bulkInsert('Farmers', [
      {
        name: 'John Doe',
        phone_number: '254712345678',
        location: 'Kakamega',
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: 'Jane Wambui',
        phone_number: '254711111111',
        location: 'Nakuru',
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ]);
  },

  async down (queryInterface, Sequelize) {
    return queryInterface.bulkDelete('Farmers', null, {});
  }
};
```
Run the seed command
```
npx sequelize-cli db:seed:all
```
To undo seeds:
```
npx sequelize-cli db:seed:undo:all
```