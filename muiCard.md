[`https://mui.com/components/`**cards**/](https://mui.com/components/cards/ "Cards contain content and actions about a single subject.")

the **`muiCard`** takes in four **`props`**  
it may make sense to fork a **`mapCard`** from the **`muiCard`**?

### **`Home.js`**

```javaScript
import MuiCard from "../components/muiCard";

      <MuiCard
        mapImage={svg_art}
        mapTitle="tMX"
        mapDescription="Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quos blanditiis tenetur unde suscipit, quam beatae rerum inventore consectetur, neque doloribus, cupiditate numquam dignissimos laborum fugiat deleniti? Eum quasi quidem quibusdam."
        mapLink="https://www.google.com"
      />
```

### **`MuiCard.js`**

```javaScript

// import * as React from 'react';
// import svg_art from "../assets/coding_art.svg";

import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import CardMedia from '@mui/material/CardMedia';
import Typography from '@mui/material/Typography';
import { Button, CardActionArea, CardActions } from '@mui/material';

export default function MultiActionAreaCard({ mapImage, mapTitle, mapDescription, mapLink }) {
  return (
    <Card sx={{
      bgcolor: "primary.main",
      maxWidth: 345
    }}
      variant="outlined"
    >
      <CardActionArea>
        <CardMedia
          component="img"
          height="140"
          // image="/static/images/cards/contemplative-reptile.jpg"
          // alt="green iguana"
          alt="funky illustration"
          src={mapImage}
        // src={svg_art}
        />
        <CardContent>
          <Typography gutterBottom variant="h5" component="div">
            {/* tMX */}
            {mapTitle}
          </Typography>
          <Typography variant="body2" color="text.secondary">
            {mapDescription}
            Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quos
            blanditiis tenetur unde suscipit, quam beatae rerum inventore
            consectetur, neque doloribus, cupiditate numquam dignissimos laborum
            fugiat deleniti? Eum quasi quidem quibusdam.
          </Typography>
        </CardContent>
      </CardActionArea>
      <CardActions
      // bgcolor="secondary.main"
      // color="secondary"
      >
        <Button
          size="small"
          color="secondary"
        >
          {/* Share */}
          {mapLink}
        </Button>
      </CardActions>
    </Card>
  );
}

```
![Screenshot 2022-02-17 at 03-12-22 🏍️ tMX](https://user-images.githubusercontent.com/7327259/154548274-86e3df19-87d7-4c21-bd31-0c9f99982480.png)
