<script setup lang="ts">
  const recipes = [
    {
      title: 'Palačinky',
      prepTime: 20,
      difficulty: 'easy',
      servings: 4,
      image: 'https://images.unsplash.com/photo-1567620832903-9fc6debc209f?w=400',
      description: 'Klasické palačinky s marmeládou nebo nutellou. Rychlé a jednoduché.'
    },
    {
      title: 'Špagety Carbonara',
      prepTime: 25,
      difficulty: 'medium',
      servings: 2,
      image: 'https://i0.wp.com/seds.org/wp-content/uploads/2020/02/placeholder.png?fit=1200%2C800&ssl=1&w=640',
      description: 'Italské špagety se slaninou, vejci a sýrem. Cremová klasika.'
    },
    {
      title: 'Čokoládový dort',
      prepTime: 90,
      difficulty: 'hard',
      servings: 8,
      description: 'Luxusní tříposchoďový dort s čokoládovým krémem a ganache.'
    },
    {
      title: 'Guacamole',
      prepTime: 10,
      difficulty: 'easy',
      servings: 6,
      image: 'https://www.allrecipes.com/thmb/p4OH2iCMjg6-cgzI__Nwn9VR-r0=/0x512/filters:no_upscale():max_bytes(150000):strip_icc()/AR-RM-14064-easy-guacamole-ddmfs-3x4-9e4a1eb1bb34421a99db675b53a29e53.jpg',
      description: 'Mexický avokádový dip s rajčaty, cibulí a limetkou. Osvěžující!'
    },
    {
      title: 'Hovězí Wellington',
      prepTime: 120,
      difficulty: 'hard',
      servings: 4,
      image: 'https://i0.wp.com/seds.org/wp-content/uploads/2020/02/placeholder.png?fit=1200%2C800&ssl=1&w=640',
      description: 'Prémiové hovězí maso v listovém těstě s houbovou pastou.'
    }
]</script>

<template>
  <div class="bg-gradient"></div>
  <main>
    <h1>Kniha receptů</h1>
    <section>
      <RecipeCard
        v-for="recipe in recipes"
        :key="recipe.title"
        :title="recipe.title"
        :prepTime="recipe.prepTime"
        :difficulty="recipe.difficulty"
        :servings="recipe.servings"
        :image="recipe.image"
        :description="recipe.description"
      />
    </section>
  </main>
</template>


<style scoped>
.bg-gradient {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  width: 100vw;
  height: 100vh;
  z-index: -1;
  background: linear-gradient(135deg, #b2d9f5 0%, #79d7e7 100%);
  background-attachment: fixed;
}
main {
 min-height: 100vh;
  position: relative;
  z-index: 1;
}
h1 {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 30px;
  color: #7d828c;
}

section {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  justify-content: center;
  padding: 20px 0;
}

</style>

