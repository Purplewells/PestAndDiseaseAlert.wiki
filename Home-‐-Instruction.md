## Welcome to the PestAndDiseaseAlert wiki!
Here is a guide for creating the REST API structure and Sequelize model files in a Node.js (Express + Sequelize) project for your USSD agricultural MVP.
### Project Structure Overview
```
agro-ussd-api/
│
├── config/
│   └── config.js
├── models/
│   └── index.js
│   └── user.js
│   └── farmer.js
│   └── alert.js
│   └── report.js
│   └── feedback.js
│   └── group.js
├── controllers/
│   └── user.controller.js
│   └── alert.controller.js
│   └── ...
├── routes/
│   └── user.routes.js
│   └── alert.routes.js
├── seeders/
│   └── sample-seed.js
├── app.js
└── package.json

```
#### Sequelize Model Examples
models/user.js
```
module.exports = (sequelize, DataTypes) => {
  const User = sequelize.define('User', {
    name: DataTypes.STRING,
    email: DataTypes.STRING,
    password_hash: DataTypes.STRING
  }, {});
  return User;
};

```
#### models/farmer.js
```
module.exports = (sequelize, DataTypes) => {
  const Farmer = sequelize.define('Farmer', {
    name: DataTypes.STRING,
    phone_number: DataTypes.STRING,
    location: DataTypes.STRING
  }, {});
  return Farmer;
};
```
#### model/alert
```
module.exports = (sequelize, DataTypes) => {
  const Alert = sequelize.define('Alert', {
    title: DataTypes.STRING,
    body: DataTypes.TEXT,
    created_by: DataTypes.INTEGER,
    scheduled_at: DataTypes.DATE,
    status: DataTypes.STRING
  }, {});
  return Alert;
};
```
You’ll also define associations in models/index.js.

### REST API Routes
#### routes/alert.routes.js
```
const express = require('express');
const router = express.Router();
const alertController = require('../controllers/alert.controller');

router.get('/', alertController.getAllAlerts);
router.post('/', alertController.createAlert);
router.get('/:id', alertController.getAlertById);
router.put('/:id', alertController.updateAlert);
router.delete('/:id', alertController.deleteAlert);

module.exports = router;
```

### Controllers
#### controllers/alert.controller.js

```
const { Alert } = require('../models');

exports.getAllAlerts = async (req, res) => {
  const alerts = await Alert.findAll();
  res.json(alerts);
};

exports.createAlert = async (req, res) => {
  const alert = await Alert.create(req.body);
  res.status(201).json(alert);
};

exports.getAlertById = async (req, res) => {
  const alert = await Alert.findByPk(req.params.id);
  if (!alert) return res.status(404).send('Not found');
  res.json(alert);
};

exports.updateAlert = async (req, res) => {
  const alert = await Alert.findByPk(req.params.id);
  if (!alert) return res.status(404).send('Not found');
  await alert.update(req.body);
  res.json(alert);
};

exports.deleteAlert = async (req, res) => {
  const alert = await Alert.findByPk(req.params.id);
  if (!alert) return res.status(404).send('Not found');
  await alert.destroy();
  res.status(204).send();
};

```

### Sequelise
```
npx sequelize-cli init
```
#### Configure your database in config/config.js
```
module.exports = {
  development: {
    username: "root",
    password: "password",
    database: "agro_ussd",
    host: "127.0.0.1",
    dialect: "mysql"
  }
};

```

### Start the App
##### app.js
```
const express = require('express');
const app = express();
const bodyParser = require('body-parser');

app.use(bodyParser.json());

const alertRoutes = require('./routes/alert.routes');
app.use('/api/alerts', alertRoutes);

// Add other routes here...

app.listen(3000, () => {
  console.log('Server started on http://localhost:3000');
});

```