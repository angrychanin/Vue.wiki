`<template>
  <mdb-card class="card-image mb-5 d-flex justify-content-center align-items-center">
    <mdb-form-inline class="md-form">
      <mdbIcon icon="search" />
      <mdb-input type="text" placeholder="Search" aria-label="Search" />
    </mdb-form-inline>
  </mdb-card>
</template>

<script>
import { mdbIcon, mdbFormInline, mdbInput, mdbCard, mdbBtn } from "mdbvue";
export default {
  components: {
    mdbIcon,
    mdbFormInline,
    mdbInput,
    mdbCard,
    mdbBtn
  }
};
</script>

<style scoped>
.card-image {
  background-image: url(https://mdbootstrap.com/img/Photos/Others/gradient1.jpg);
  background-size: cover;
  height: 250px;
}
</style>`