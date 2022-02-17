
[_**`https://mui.com/components/`**_**image-list**/](https://mui.com/components/image-list/#custom-image-list "Cards contain content and actions about a single subject.")

the **`muImageCard`** takes in four **`props`**  


### **`Home.js`**

```javaScript
import MuImageCard from "../components/muImageCard";

      <MuImageCard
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
![Screenshot 2022-02-17 at 12-42-48 Image list React component - MUI](https://user-images.githubusercontent.com/7327259/154543656-c9210369-9bea-4078-874a-242b7e0c2c26.png)
