# 💑 PP Couple API

Free matching couple profile pictures via GitHub Raw CDN.
No API key, no rate limits.

## 📦 Data

[`ppcouple.json`](./ppcouple.json) — each entry is a matching pair:

```json
{
  "number": "1",
  "male": "https://i.pinimg.com/xxx/.../male.jpg",
  "female": "https://i.pinimg.com/xxx/.../female.jpg"
}
```

Base link:

```
https://raw.githubusercontent.com/urjawadx/cpp/main/ppcouple.json
```

## 🚀 Fetch Random Pfp

```js
import axios from 'axios';

const fetchCouplePP = async () => {
    const { data } = await axios.get(
        'https://raw.githubusercontent.com/urjawadx/cpp/main/ppcouple.json',
        {
            headers: {
                'User-Agent': 'Mozilla/5.0',
                'Accept': 'application/json'
            }
        }
    );
    return data[Math.floor(Math.random() * data.length)];
};

const pair = await fetchCouplePP();
console.log(pair);
```

Axios automatically parses JSON, so `data` is already the pairs array.
Pick a random entry and you get one matching pair.

## ✅ Result

```js
{
  number: '1',
  male: 'https://i.pinimg.com/xxx/.jpg',
  female: 'https://i.pinimg.com/xxx.jpg'
}
```

- `pair.male` — 👦 Male profile picture
- `pair.female` — 👩 Female profile picture

## 👨‍💻 Author

**JawadTechX** [GitHub](https://github.com/urjawadx)

> © Powered by JawadTechX
