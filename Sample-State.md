```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        companyName: 'Apple Inc.',
        symbol: 'AAPL',
        ceo: "Timothy D. Cook",
        exchange: "Nasdaq Global Select",
        hqLocation: 'Cupertino, California',
        marketCap: 760334287200,
        peRatio: 25.5,
        dividendYield: 1.7280395,
        avgTotalVolume: 29623234,
      },
      2: {
        id: 2,
        companyName: 'Tesla, Inc.',
        symbol: 'TSLA',
        ceo: "Elon Musk",
        exchange: "Nasdaq Global Select",
        hqLocation: 'Palo Alto, California',
        marketCap: 50900000000,
        peRatio: null,
        dividendYield: 0.00,
        avgTotalVolume: 8830000,
      },
      3: {
        id: 3,
        companyName: 'Disney',
        symbol: 'AAPL',
        ceo: "Robert A. Iger",
        exchange: "Nasdaq Global Select",
        hqLocation: 'Burbank, California',
        marketCap: 172880000000,
        peRatio: 15.77,
        dividendYield: 1.44,
        avgTotalVolume: 7950000,
      },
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

    transactions: {
      1: {
        id: 1,
        stockId: 1,
        userId: 11,
        share_price: 172.97,
        share_differential: 11,
        transaction_date: 1997-07-16T19:20:30.45+01:00,

      },

      2: {
        id: 2,
        stockId: 2,
        userId: 1,
        share_price: 294.71,
        share_differential: 2,
        transaction_date: 1997-07-16T19:20:30.45+01:00,
      },
      3: {
        id: 3,
        stockId: 2,
        userId: 2,
        share_price: 115.25,
        share_differential: -4,
        transaction_date: 1997-07-16T19:20:30.45+01:00,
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