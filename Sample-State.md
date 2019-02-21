```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        ticker_symbol: 'AAPL'
      },
      2: {
        id: 2,
        ticker_symbol: 'TSLA'
      },
      3: {
        id: 3,
        ticker_symbol: 'GPRO'
      }
    },
    users: {
      11: {
        id: 11,
        username: "Yoni_Bear",
        buying_power: 1035.26,
        
      },
      25: {
        id: 25,
        username: "peaceyodudes",
        buying_power: 307.20,
      }
    },

    watch_list: {
      11: {
        id: 11,
        user_id: 11,
        stock_id: 3,
      },

      25: {
        id: 25,
        user_id: 25,
        stock_id: 2,
      }
    }

    portfolio: {
      12: {
        id: 12
        user_id: 11,
        stock_id: 3,
        shares: 5.3
      },

      15: {
        id: 15,
        user_id: 25,
        stock_id: 2,
        shares: 70.5
      }
    }
  }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    purchaseForm: ["Insufficient Buying Power"],
    sellingForm: ["Insufficient Shares"],
  },
  session: { currentUserId: 25 }
}
```