<script setup>

  import {Notyf} from 'notyf';
	import {ref, onMounted, onBeforeUnmount} from 'vue';

	const notyf = new Notyf();

	const firstName = ref("");
	const lastName = ref("");
  const email = ref("");
  const phoneNum = ref("");
	const message = ref("");
	const isLoading = ref(false);


	const WEB3FORMS_ACCESS_KEY = "fda113e8-f2c1-4dc8-87a7-c394a055e7da"; 

	
	const subject = "New message from Portfolio Contact Form";

	const submitForm = async () => {
		if(!recaptchaToken.value) {
			notyf.error('Please verify that you are not a robot');

			return;
		}
		isLoading.value = true;

		try {

			const response = await fetch("https://api.web3forms.com/submit", {
				method: "POST",
				headers: {
					"Content-Type": "application/json",
					Accept: "application/json"
				},
				body: JSON.stringify({
					access_key: WEB3FORMS_ACCESS_KEY,
					subject: subject,
				  firstName:firstName.value,
	        lastName:lastName.value,
          email:email.value,
          phoneNum:phoneNum.value,
					message: message.value
				})
			})


			const result = await response.json();

				if (result.success) {
					console.log(result);
					isLoading.value = false;
					notyf.success("Message Sent!");
				}
		} catch (error) {
			console.log(error);
			isLoading.value = false;
			notyf.error("Failed to send message.");
		} finally {

			resetRecaptcha();
		}

	}

	/*reCAPTCHA Integration*/

    const SITE_KEY = '6LdMNQwtAAAAAISbmhlglcRKJuhKJnBoijWZxVGe';  // Replace with your site key
    const recaptchaContainer = ref(null);
    const recaptchaWidgetId = ref(null);
    const recaptchaToken = ref('');
    function onRecaptchaSuccess(token) {
        recaptchaToken.value = token;
    }

  
    function onRecaptchaExpired() {
        recaptchaToken.value = '';
    }


    function renderRecaptcha() {

        if (!window.grecaptcha) {
            console.error('reCAPTCHA not loaded');
            return;
        }

        recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
            sitekey: SITE_KEY,
            size: 'normal',
            callback: onRecaptchaSuccess,
            'expired-callback': onRecaptchaExpired,
        });
    }

    function resetRecaptcha() {
        if (recaptchaWidgetId.value !== null) {
        	window.grecaptcha.reset(recaptchaWidgetId.value);
        	recaptchaToken.value = '';
        }
    }

    onMounted(() => {
    
    const interval = setInterval(() => {
        if (window.grecaptcha && window.grecaptcha.render) {
            renderRecaptcha();
        
            clearInterval(interval);
        }
 
    }, 100);

	onBeforeUnmount(() => {
	  clearInterval(interval);
	});
});  


</script>

<template>
  <div class="container-fluid wrapper-contact" id="contact-section">
    <div class="container d-flex justify-content-center">
      <form id="contact" class="w-100" @submit.prevent="submitForm">
        <div class="row text-light mx-auto text-center p-4 p-md-5">
        
          <div class="col-12 mb-4">
            <h2 class="section-title fw-bold">Contact Me</h2>
            <p class="col-12 col-md-10 mx-auto description-text mt-3 mb-0">
              Feel free to reach out if you’d like to collaborate, discuss a project, or explore new opportunities. 
              I’m always open to connecting with professionals, clients, and fellow developers. Let’s build something great together!
            </p>
          </div>
          
    
          <div class="row g-4 justify-content-center mx-auto mb-2 custom-fields-container">
            <div class="col-12 col-sm-6 col-md-5">
              <input v-model="firstName"
              type="text" class="form-control custom-input" id="firstName" placeholder="First Name" required>
            </div>

            <div class="col-12 col-sm-6 col-md-5">
              <input v-model="lastName"
              type="text" class="form-control custom-input" id="lastName" placeholder="Last Name" required>
            </div>

            <div class="col-12 col-sm-6 col-md-5">
              <input v-model="email"
              type="email" class="form-control custom-input" id="emailAddress" placeholder="Email" required>
            </div>

            <div class="col-12 col-sm-6 col-md-5">
              <input v-model="phoneNum"
              type="tel" class="form-control custom-input" id="phoneNumber" placeholder="Phone Number">
            </div>

            <div class="col-12 col-md-10 mt-4">
              <textarea v-model="message"
              class="form-control custom-textarea" id="messageBox" rows="5" placeholder="Your Message" required></textarea>
            </div>
          </div>

         
          <div class="col-12 mt-4">
            <button type="submit" class="btn submit-btn mx-auto" :disabled="isLoading">{{isLoading ? 'Sending...' : 'Submit'}}</button>
          </div>
          
        </div>
        <!-- reCAPTCHA-->
            <div class="col-12 col-md-10 d-flex justify-content-start mt-2">
              <div ref="recaptchaContainer"></div>
            </div>
      </form>
    </div>
  </div>
</template>

<style scoped>

</style>