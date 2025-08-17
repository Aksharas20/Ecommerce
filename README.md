# Ecommerce
Simple E-commerce Product Catalog  Tools  Frontend: React.js with React Hooks, React Router  Backend: Node.js, Express.js  Database: MongoDB
cd /mnt/data/mern-ecommerce-catalog/server
cp .env.example .env
# edit .env and set MONGODB_URI (e.g. mongodb://127.0.0.1:27017/mern_shop)

npm install
npm run seed   # optional: loads sample products
npm run dev
cd /mnt/data/mern-ecommerce-catalog/client
npm install
npm run dev
