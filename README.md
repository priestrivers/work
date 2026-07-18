
const nameFor = (id) => ({ 1: "Amina", 2: "Brian" }[id] || "Unknown");

function getUserCb(userId, cb) {
  setTimeout(() => {
    if (!userId) return cb(new Error("Missing userId"));
    cb(null, { id: userId, name: nameFor(userId) });
  }, 400);
}

function getOrdersCb(user, cb) {
  setTimeout(() => {
    cb(null, [
      { id: 101, amount: 20 },
      { id: 102, amount: 35 },
    ]);
  }, 400);
}

function getOrderTotalCb(orders, cb) {
  setTimeout(() => {
    const total = orders.reduce((sum, o) => sum + o.amount, 0);
    cb(null, total);
  }, 400);
}

// Caller — callback version (this nesting is what we're about to fix)
getUserCb(1, (err, user) => {
  if (err) return console.error("A error:", err.message);
  getOrdersCb(user, (err, orders) => {
    if (err) return console.error("A error:", err.message);
    getOrderTotalCb(orders, (err, total) => {
      if (err) return console.error("A error:", err.message);
      console.log(`A: ${user.name} spent ${total}`);
    });
  });
});


// convert each step to a Promise, then CHAIN them.

// B1: each function now RETURNS a Promise
// (resolve on success; reject with an Error on failure).
function getUser(userId) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (!userId) return reject(new Error("Missing userId"));
      resolve({ id: userId, name: nameFor(userId) });
    }, 400);
  });
}

function getOrders(user) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve([
        { id: 101, amount: 20 },
        { id: 102, amount: 35 },
      ]);
    }, 400);
  });
}

function getOrderTotal(orders) {
  return new Promise((resolve) => {
    setTimeout(() => {
      const total = orders.reduce((sum, o) => sum + o.amount, 0);
      resolve(total);
    }, 400);
  });
}

// B2: chain the three with .then()
//  - RETURN the next promise inside each .then (or the chain breaks)
//  - use a SINGLE .catch at the end
//  - final log: `B: ${user.name} spent ${total}`
//  - chaining loses earlier values, so we keep `user` in an outer variable
//    to still have it by the time we reach the final .then()
let userForB;

getUser(1)
  .then((user) => {
    userForB = user;
    return getOrders(user);
  })
  .then((orders) => getOrderTotal(orders))
  .then((total) => console.log(`B: ${userForB.name} spent ${total}`))
  .catch((err) => console.error("B error:", err.message));


// PART C — refactor the SAME flow to async/await.

// C1: awaits getUser → getOrders → getOrderTotal, wrapped in try/catch.
// Notice: user, orders AND total are all in scope here — no juggling.
async function checkout(userId) {
  try {
    const user = await getUser(userId);
    const orders = await getOrders(user);
    const total = await getOrderTotal(orders);
    console.log(`C: ${user.name} spent ${total}`);
  } catch (err) {
    console.error("C error:", err.message);
  }
}

// C2: call checkout(1)
checkout(1);


// BONUS — run two INDEPENDENT lookups in parallel with Promise.all
//  - fetch users 1 and 2 at the same time, then log both names.
Promise.all([getUser(1), getUser(2)])
  .then(([user1, user2]) => {
    console.log(`Bonus: ${user1.name} and ${user2.name}`);
  })
  .catch((err) => console.error("Bonus error:", err.message));
