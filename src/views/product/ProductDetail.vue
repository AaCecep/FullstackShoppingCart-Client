<template>
  <div>
    <div class="page-wrap" 
    v-if="product">
    <div class="notif" v-if="notif">
      <span>✔ Item berhasil ditambahkan ke keranjang</span>
    </div>
      <div id="img">
        <img id="img-wrap" :src="`http://localhost:8000${product.imageUrl}`" alt="">
      </div>
      <div id="product-details">
        <h1>{{ product.name }}</h1>
        <h3 id="price">RP {{ product.price }}</h3>
        <p>Average rating: {{ product.averageRating }}</p>
        <button id="add-to-cart" @click="addToCart(product.code)">Add to Cart</button>
        <p>{{ product.description }}</p>
      </div>
    </div>
    <NotFound v-else/>
  </div>
</template>

<script>
import axios from 'axios';
import NotFound from '../errors/Error404.vue'
export default {
  components:{
    NotFound
  },
  data(){
    return{
      product : [],
      notif: false
    }
  },
  methods: {
    async addToCart(product){
      await axios.post('http://localhost:8000/api/orders/user/1/add', {
        product: product
      })
      this.notif = true
    }
  },
  async created(){
    const code = this.$route.params.id
    const result = await axios.get(`http://localhost:8000/api/products/${code}`)
    this.product = result.data 
  }
  // computed: {
  //   product(){
  //     return this.products.find((p) => {
  //       return p.id === this.$route.params.id
  //     })
  //   }
  // },
}
</script >

<style scoped>
  #page-wrap {
    margin-top: 16px;
    padding: 16px;
    max-width: 600px;
  }

  #img-wrap {
    text-align: center;
  }

  img {
    width: 400px;
  }

  #product-details {
    padding: 16px;
    position: relative;
  }

  #add-to-cart {
    width: 100%;
  }

  #price {
    position: absolute;
    top: 24px;
    right: 16px;
  }
  .notif {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 16px;
  padding: 12px 16px;
  border-radius: 8px;
  background-color: #e6f4ea;
  color: #2e7d32;
  font-weight: 500;
  font-size: 14px;
  border: 1px solid #c8e6c9;
  box-shadow: 0 2px 6px rgba(0,0,0,0.05);
}
</style>