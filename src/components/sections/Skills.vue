<template>
  <section
    id="skills-section"
    class="common-padding text-flax-smoke-200 relative z-10 overflow-y-clip bg-[#0B0B0A] shadow-2xl will-change-auto sm:mt-0"
  >
    <div class="md:column-gap grid grid-cols-12">
      <h3
        id="my-skills"
        v-html="mySkills"
        class="heading-1-alt lg:heading-1 section-heading col-span-full leading-none font-extrabold uppercase md:col-span-8 md:col-start-6"
      ></h3>
    </div>

    <div class="padding-y mt-6 flex w-full justify-center">
      <div class="w-full mt-10 mx-auto">
        
        <div class="flex flex-col gap-16">
          
          <div v-for="(category, index) in technicalSkills" :key="'tech-'+index" class="flex flex-col">
            <p class="heading-5 font-bold uppercase mb-6 text-flax-smoke-100">
              ({{ category.name }})
            </p>
            <div class="grid w-full grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5">
              <div v-for="(skill, sIndex) in category.items" :key="'skill-'+sIndex" 
                   class="skill-card flex flex-col items-center justify-center p-6 border border-flax-smoke-500/30 rounded-lg bg-[#111110] hover:bg-[#1a1a19] transition-colors duration-300">
                <svg viewBox="0 0 24 24" class="w-12 h-12 mb-4 fill-current text-flax-smoke-300" v-html="skill.icon"></svg>
                <p class="heading-6 font-fancy text-center text-flax-smoke-300/85">
                  {{ skill.name }}
                </p>
              </div>
            </div>
          </div>

          <div class="flex flex-col">
            <p class="heading-5 font-bold uppercase mb-4 text-flax-smoke-100">
              (Soft Skills)
            </p>
            <p v-for="skill in softSkills" :key="skill" class="heading-6 font-fancy w-full text-balance text-flax-smoke-300/85">
              {{ skill }}
            </p>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
  import { animateSplitText } from '@/animations';
  import { textSplitterIntoChar } from '@/functions';
  import { onBeforeMount, onMounted, ref } from 'vue';
  import gsap from 'gsap';

  const mySkills = ref('Skills /');

  const technicalSkills = [
    {
      name: 'Web Development',
      items: [
        { name: 'HTML5', icon: '<path d="M1.5 0h21l-1.91 21.563L11.977 24l-8.564-2.438L1.5 0zm7.031 9.75l-.232-2.718 10.059.003.23-2.622L5.412 4.41l.698 8.01h9.126l-.326 3.426-2.91.804-2.955-.81-.188-2.11H6.248l.33 4.171L12 19.351l5.379-1.443.743-8.157H8.531z"/>' },
        { name: 'CSS3', icon: '<path d="M1.5 0h21l-1.91 21.563L11.977 24l-8.565-2.438L1.5 0zm17.09 4.41H5.41l.23 2.622h10.059l-.232 2.718H6.34l.23 2.622h8.666l-.325 3.426-2.91.804-2.955-.81-.188-2.11H6.248l.33 4.171L12 19.351l5.379-1.443.743-8.157H8.531l-.23-2.622h9.458l.832-9.043z"/>' },
        { name: 'JavaScript', icon: '<path d="M0 0h24v24H0V0zm22.034 18.276c-.175-1.095-.888-2.015-3.003-2.873-.736-.345-1.554-.585-1.797-1.14-.091-.33-.105-.51-.046-.705.15-.464.54-1.08 1.5-1.08.989 0 1.408.569 1.543 1.14l1.921-1.214C21.734 10.518 20.37 9 18.232 9c-2.316 0-3.69 1.481-3.69 3.518 0 2.227 1.838 2.872 3.567 3.597 1.107.458 1.465.733 1.465 1.378 0 .546-.388 1.258-1.571 1.258-1.565 0-2.181-.795-2.417-1.536L13.56 18.57c.435 1.5 2.106 3.43 5.025 3.43 2.768 0 3.737-1.748 3.737-3.21.059-1.378-.479-2.053-.288-2.514zm-7.905 2.924l-1.986-1.198c-.147.502-.456 1.051-1.355 1.051-1.018 0-1.416-.543-1.416-2.162V9H6.942v7.197c0 2.296.864 4.803 3.585 4.803 1.996 0 3.125-1.105 3.559-2.062z"/>' },
        { name: 'Tailwind CSS', icon: '<path d="M12.001 4.8c-3.2 0-5.2 1.6-6 4.8 1.2-1.6 2.6-2.2 4.2-1.8.913.228 1.565.89 2.288 1.624C13.666 10.618 15.027 12 18.001 12c3.2 0 5.2-1.6 6-4.8-1.2 1.6-2.6 2.2-4.2 1.8-.913-.228-1.565-.89-2.288-1.624C16.337 6.182 14.976 4.8 12.001 4.8zm-6 7.2c-3.2 0-5.2 1.6-6 4.8 1.2-1.6 2.6-2.2 4.2-1.8.913.228 1.565.89 2.288 1.624 1.177 1.194 2.538 2.576 5.512 2.576 3.2 0 5.2-1.6 6-4.8-1.2 1.6-2.6 2.2-4.2 1.8-.913-.228-1.565-.89-2.288-1.624C10.337 13.382 8.976 12 6.001 12z"/>' },
        { name: 'PHP', icon: '<path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 14.93V14h-1v-4h1v-.93c0-1.6 1.02-2.48 2.47-2.48.69 0 1.29.05 1.46.07v1.69h-1c-.79 0-.94.38-.94.92V10h1.87l-.24 1.87h-1.63v4.13c1.67-.6 2.87-2.22 2.87-4.13 0-2.42-1.97-4.39-4.39-4.39S8 9.4 8 11.82c0 1.91 1.2 3.53 2.87 4.13zm-5.83-4.13c0-2.42 1.97-4.39 4.39-4.39 1.1 0 2.1.41 2.86 1.08l-1.35 1.35c-.41-.35-.93-.56-1.51-.56-1.44 0-2.61 1.17-2.61 2.61v.9c0 1.44 1.17 2.61 2.61 2.61.58 0 1.1-.21 1.51-.56l1.35 1.35c-.76.67-1.76 1.08-2.86 1.08-2.42 0-4.39-1.97-4.39-4.39v-.08z"/>' },
        { name: 'GSAP', icon: '<path d="M12 0C5.372 0 0 5.373 0 12s5.372 12 12 12 12-5.373 12-12S18.628 0 12 0zm0 21.818c-5.422 0-9.818-4.396-9.818-9.818S6.578 2.182 12 2.182s9.818 4.396 9.818 9.818-4.396 9.818-9.818 9.818zm1.09-12.545v7.636l2.182-1.09V9.273l-2.182-1.09zm-5.454 0v4.364l2.182 1.09V9.273l-2.182 1.09zm5.454 4.364l-2.182 1.091v2.182l2.182-1.091v-2.182z"/>' }
      ]
    },
    {
      name: 'Programming Languages',
      items: [
        { name: 'C++', icon: '<path d="M22.251 10.424h-2.126V8.298h-2.1v2.126h-2.124v2.102h2.124v2.126h2.1v-2.126h2.126v-2.102zM14.07 10.424h-2.126V8.298h-2.1v2.126H7.72v2.102h2.124v2.126h2.1v-2.126h2.126v-2.102zM12 0C5.373 0 0 5.373 0 12s5.373 12 12 12 12-5.373 12-12S18.627 0 12 0zm-1.841 17.513c-3.134 0-5.672-2.463-5.672-5.503 0-3.041 2.538-5.503 5.672-5.503 1.493 0 2.84.58 3.84 1.524l-1.503 1.517c-.596-.605-1.428-.98-2.337-.98-1.833 0-3.321 1.502-3.321 3.354s1.488 3.353 3.321 3.353c.895 0 1.706-.358 2.296-.94l1.506 1.492c-1.002.946-2.35 1.542-3.842 1.542z"/>' },
        { name: 'Dart', icon: '<path d="M12.001 0a2.809 2.809 0 0 0-1.986.822L1.82 9.018a2.808 2.808 0 0 0 0 3.972l8.194 8.196a2.809 2.809 0 0 0 3.972 0l8.194-8.196a2.808 2.808 0 0 0 0-3.972l-8.195-8.196A2.809 2.809 0 0 0 12.001 0zm0 2.219l8.196 8.196-8.196 8.196-8.196-8.196 8.196-8.196z"/>' },
        { name: 'Python', icon: '<path d="M12.015 1.51C8.75 1.51 8.52 2.99 8.52 2.99L8.49 4.67h5.05v.71H5.83s-2.82-.12-2.82 2.9c0 3.03.3 3.19.3 3.19h1.5v-1.47c0-1.74 1.44-3.14 3.17-3.14h3.69s1.65-.03 1.65-1.62c0-1.6-.02-3.23-.02-3.23s-.18-1.44-1.28-1.48v-.02zm-1.87 1.05c.34 0 .62.29.62.64S10.48 3.84 10.14 3.84s-.63-.29-.63-.64.28-.64.63-.64zm7.33 3.03s-2.82-.12-2.82 2.9h-1.5v1.47c0 1.74-1.44 3.14-3.17 3.14H6.29s-1.65.03-1.65 1.62c0 1.6.02 3.23.02 3.23s.18 1.44 1.28 1.48v.02c3.26.01 3.5-.02 3.5-.02l.03-1.68H5.97c-.34 0-.62-.29-.62-.64s.28-.64.62-.64h5.04s2.82.12 2.82-2.9c0-3.03-.3-3.19-.3-3.19z"/>' }
      ]
    },
    {
      name: 'Core Areas',
      items: [
        { name: 'Database Management', icon: '<path d="M12 2C6.48 2 2 4.24 2 7v10c0 2.76 4.48 5 10 5s10-2.24 10-5V7c0-2.76-4.48-5-10-5zm0 18c-4.42 0-8-1.79-8-4v-1.72c2.19 1.64 5.3 2.72 8 2.72s5.81-1.08 8-2.72V16c0 2.21-3.58 4-8 4zm8-6.19c-2.07 1.67-5.06 2.69-8 2.69s-5.93-1.02-8-2.69V9.81C4.07 11.48 7.06 12.5 10 12.5s5.93-1.02 8-2.69v2.01zM12 10.5c-4.42 0-8-1.79-8-4s3.58-4 8-4 8 1.79 8 4-3.58 4-8 4z"/>' },
        { name: 'Data Science', icon: '<path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zM9 17H7v-7h2v7zm4 0h-2V7h2v10zm4 0h-2v-4h2v4z"/>' },
        { name: 'Machine Learning', icon: '<path d="M12 1C5.925 1 1 5.925 1 12s4.925 11 11 11 11-4.925 11-11S18.075 1 12 1zm0 20.31A9.321 9.321 0 0 1 2.69 12a9.32 9.32 0 0 1 4.54-7.99l2.76 4.78-4.14 2.39L6.87 13l4.15-2.4v4.78h2.06v-4.78l4.15 2.4 1.02-1.81-4.14-2.39 2.76-4.78A9.32 9.32 0 0 1 21.31 12 9.321 9.321 0 0 1 12 21.31zm-2.06-15.68L7.18 10.43c.96-.92 2.26-1.54 3.66-1.7l-.9-3.1zm4.12 0l-.9 3.1c1.4.16 2.7.78 3.66 1.7l-2.76-4.8z"/>' }
      ]
    }
  ];

  const softSkills = ['Communication', 'Time Management', 'Leadership Qualities', 'Presentation Skills'];

  onBeforeMount(() => {
    mySkills.value = textSplitterIntoChar('Skills\u00A0/', true, true);
  });

  onMounted(() => {
    animateSplitText(
      '#my-skills .letters',
      '#my-skills',
      1,
      0.01,
      0,
    );

    gsap.fromTo(
      '.skill-card',
      { opacity: 0, y: 50 },
      {
        opacity: 1,
        y: 0,
        duration: 0.8,
        stagger: 0.1,
        ease: 'power3.out',
        scrollTrigger: {
          trigger: '#skills-section',
          start: 'top 70%',
          toggleActions: 'play none none reverse',
        },
      }
    );
  });
</script>
