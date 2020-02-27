```javascript
{

  entities: {

    stocks: {

      1: {
        id: 1,
        name: 'Apple'
        tickerSymbol: 'AAPL',
        ceo: 'Tim Cook',
        sector: 'Technology',
      },
      25: {
        id: 15,
        name: 'Google'
        tickerSymbol: 'GOOGL',
        ceo: 'Sundar Pichai',
        sector: 'Technology',
      }
    },
    users: {
      1: {
        id: 1,
        username: "eric_h",
        email: "eric_h@hotmail.com 
      },
      25: {
        id: 25,
        username: "robinh",
        email: "robinh123@yahoo.com
      }
    },
    transactions: {
      10: {
        userId: 1,
        stockId: 100,
        sharesBought: 1000,
        sharesSellPrice: 0.00,
        sharesBuyPrice: 1190.00,
        isComplete: false
      },
      1445: {
        userId: 7,
        stockId: 1560,
        sharesBought: 50,
        sharesSellPrice: 410.00,
        sharesBuyPrice: 540.00,
        isComplete: true
      }
    },
    watchList: {
      10: {
        userId: 11,
        stockId: 1,
      },
      1000: {
        userId: 501,
        stockId: 20,
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {

    login: ["Incorrect username/password combination"],
    stockBuy: ["Insufficient funds to purchase order"]

  },

  session: { currentUserId: 25 }

}
```