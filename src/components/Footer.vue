<script setup lang="ts">
import FacebookIcon from "./svg/FacebookIcon.vue";
import InstagramIcon from "./svg/InstagramIcon.vue";
import Logo from "./svg/Logo.vue";
import MailIcon from "./svg/MailIcon.vue";
import GooglePay from "./svg/payment/GooglePay.vue";
import Mastercard from "./svg/payment/Mastercard.vue";
import Paypal from "./svg/payment/Paypal.vue";
import Visa from "./svg/payment/Visa.vue";
import PhoneIcon from "./svg/PhoneIcon.vue";
import TwitterIcon from "./svg/TwitterIcon.vue";
import YoutubeIcon from "./svg/YoutubeIcon.vue";
</script>

<template>
  <footer class="bg-[#fbf8f4] pt-24 pb-5">
    <div class="container mx-auto px-3 md:px-5">
      <div class="flex flex-wrap">
        <div class="">
          <h3 class="footer__title">Products</h3>
          <ul class="footer__list mt-16">
            <li><a href="#">Black tea</a></li>
            <li><a href="#">Green tea</a></li>
            <li><a href="#">White tea</a></li>
            <li><a href="#">Oolong tea</a></li>
            <li><a href="#">Pu-erh tea</a></li>
          </ul>
        </div>
        <div class="mx-auto">
          <h3 class="footer__title">Company</h3>
          <ul class="footer__list mt-16">
            <li><a href="#">About Us</a></li>
            <li><a href="#">Contact Us</a></li>
            <li><a href="#">Our Blog</a></li>
            <li><a href="#">FAQ</a></li>
            <li><a href="#">Shipping & Delivery</a></li>
            <li><a href="#">Refund policy</a></li>
            <li><a href="#">Terms of Service</a></li>
          </ul>
        </div>
        <div>
          <div class="flex flex-wrap gap-10 max-w-none md:max-w-[270px] lg:max-w-none">
            <div class="md:max-w-[270px] mt-25 md:mt-0 lg:mt-25">
              <p>
                “Tea is a journey. It can take you to new places and open your
                mind to new experiences. Let every sip transport you to a world
                of wonder and possibility”
              </p>
              <span class="block md:max-w-[130px] mt-5 text-xs"
                >Dragomir Teodorescu, Tealuxe owner</span
              >
            </div>
            <div class="md:max-w-[270px]">
              <h3 class="footer__title">Stay In Touch</h3>
              <p class="mt-16">
                Please feel free to contact us via the email of phone. We would
                be happy to hear from you!
              </p>
              <div class="flex items-center mt-5">
                <Logo />
                <div class="ml-10">
                  <a class="flex items-center my-5" href="tel:+370680123456">
                    <PhoneIcon />
                    <span class="ml-2.5">+370 680 123456</span>
                  </a>
                  <a class="flex items-center my-5" href="mailto:info@tealuxe.com">
                    <MailIcon />
                    <span class="ml-2.5">info@tealuxe.com</span>
                  </a>
                </div>
              </div>
              <div class="flex justify-center items-center gap-5 mt-10">
                <a href="#">
                  <FacebookIcon />
                </a>
                <a href="#">
                  <YoutubeIcon />
                </a>
                <a href="#">
                  <InstagramIcon />
                </a>
                <a href="#">
                  <TwitterIcon />
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="max-w-[470px] flex justify-between items-center mt-25">
        <p>© Tealuxe, 2023</p>
        <div class="flex justify-center items-center gap-5">
          <a href="#">
            <Mastercard />
          </a>
          <a href="#">
            <Visa />
          </a>
          <a href="#">
            <GooglePay />
          </a>
          <a href="#">
            <Paypal />
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<style>
h3.footer__title {
  font-family: "Cormorant-Regular";
  font-size: 24px;
  font-weight: 400;
}
ul.footer__list > li {
  margin-bottom: 20px;
  font-family: "OpenSans-Regular";
  font-size: 18px;
}
</style>
